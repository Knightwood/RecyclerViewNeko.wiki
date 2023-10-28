# 起源

去年偶然看到了github上的baseAdapter，一个7年前由鸿洋大神写的库，在这个库里，viewholder的创建和绑定部分被拿出来了，交给了一个叫做ItemViewDelegate的类去描述viewholder，如下面的代码。

```kotlin
class delegate1 : ItemViewDelegate<String> {
    	//布局id
        override fun getItemViewLayoutId(): Int = R.layout.item_1
		//这里比较抽象，因为不用viewtype了，而是通过判断数据是否是当前ItemViewDelegate应该显示的类型，如果是，返回true。（viewtype由ItemViewDelegateManager内部直接生成）
        override fun isForViewType(item: String?, position: Int): Boolean {
            val tmp = position % 2
            return tmp == 0
        }
    //数据绑定到viewholder
        override fun convert(holder: ViewHolder?, t: String?, position: Int) {
            holder?.getView<TextView>(R.id.tv1)?.text = t.toString()
        }

    }
```

在adapter创建viewholder时，需要向ItemViewDelegateManager查询ItemViewDelegate信息，然后创建viewholder和绑定数据。这在现在的一些rv库中几乎看不到这样的设计，大家都在搞各种继承viewholder，然后使用的时候同样不停的继承。之后我又学了compose，写起列表来非常简单，函数式的声明也很友好，于是，在半年前，我有了一个想法，并花了几天时间进行实现：

大量使用dsl形式，再也不用自己定义adapter和viewholder，支持viewbinding，覆盖了普通的adapter，listAdapter，pagingAdapter，concatAdapter，简化使用的工具。

还可以给任意适配器添加header，footer，以及状态页和动画。

还有拖拽和侧滑功能，上拉加载和下拉刷新等。

尽可能易于使用，并保留灵活性，不做魔改。



## 关于库的使用

github地址：[Knightwood/RecyclerViewNeko: 一个简化recyclerview使用的库，类似声明式写法的尝试。 (github.com)](https://github.com/Knightwood/RecyclerViewNeko)

* 一个简单的例子（只展示了最基本的使用）

```kotlin
//预定义数据
val d: MutableList<String> = mutableListOf()
d.addAll(listOf("a", "b", "c", "item1"))

//泛型指定了此recyclerview显示什么类型的数据
val neko = neko<String>(rv) {
    //内置默认LinearLayoutManager,可以在这里修改
    layoutManager=GridLayoutManager(this@MainActivity,2) //替换默认的布局管理器

    //添加单种类的"viewholder"，以及数据绑定到viewholder
    addSingleItemView(R.layout.item_1) { holder, data, position ->
        //数据绑定到viewholder
        holder.getView<TextView>(R.id.tv1)?.text = data.toString()
        //或者使用viewbinding
        holder.with<Item1Binding> {
            //使用viewbinding绑定数据
        }
    }
    
    //对于多种viewtype
 	//一种方式是根据数据类型返回不同的viewtype
    //当不指定这个解析器时，就得重写ItemViewDelegate中的isForViewType方法来判断viewtype
    viewTypeParser = ViewTypeParser<String> { data, pos ->
         if (data == "item1") 1 else 2
    }    
    //并使用addItemView添加ItemViewDelegate
    addItemView(R.layout.item_1, 1) { holder, data, position ->
                //数据绑定到viewholder
                holder.with<Item1Binding> {
                    //使用viewbinding
                }
            }
    
   //或者依旧使用开头的思路的方式，不用写viewtype和 viewTypeParser
    addItemView(R.layout.item_1,isThisView = { data: String, pos: Int ->
        //像上面那样，判断此数据是否有该ItemViewDelegate显示
        return@addItemView data == "item1"
    }) { holder, data, position ->
        //数据绑定到viewholder
        holder.with<Item1Binding> {
            //使用viewbinding
        }
   }   
    
    
    //设置动画，对于concat连接的adapter,可以分别设置不同的动画。
    configAnim {
        itemAnimation = SlideInLeftAnimation()
    }
    // .....
    //给整个itemview设置点击事件
    itemClickListener = ItemClickListener { view, holder, position ->
        Toast.makeText(applicationContext, mDatas[position], Toast.LENGTH_LONG).show()
    }
    //设置长按事件
    itemLongClickListener = ItemLongClickListener { view, holder, position ->
        Toast.makeText(applicationContext, mDatas[position], Toast.LENGTH_LONG).show()
        true//事件被消费
    }

}.show(d)//调用show方法完成recycleview的显示，也就是setAdapter()

//直接获取相应类型的adapter刷新数据
neko.nekoAdapter.notifyItemChanged(3)
```

## 实现思路

先继承adapter和viewholder作为内部使用，并写一个config类，与adapter互相引用。adapter将创建viewholder，查找viewtype，绑定数据，运行动画等都委托给config类，这样，各种adapter相似的代码都可以被简化。

示例：

adapter的工作都委托给config类处理

```
class NekoAdapter(
    var config: BaseConfig<out Any>
) : RecyclerView.Adapter<BaseViewHolder>(), INekoAdapter {
	
	//创建ViewHolder
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): BaseViewHolder =
        config.createViewHolder(parent, viewType)
	
    override fun getItemCount(): Int = config.dataSize()

	//绑定数据
    override fun onBindViewHolder(holder: BaseViewHolder, position: Int) =
        config.bindData(holder, position)
	
	获取viewtype
    override fun getItemViewType(position: Int): Int = config.parseItemViewType(position)

	//运行动画
    override fun onViewAttachedToWindow(holder: BaseViewHolder) {
        config.runAnim(holder)
    }
}
```

在config类中要有什么呢？

context，recyclerview，layoutmanager，adapter，ItemViewDelegateManager，动画配置等公共的东西

对于不同的adapter可能会有所差异，所以先搞一个公共的父类出来

```kotlin
sealed class IConfig(
    var context: Context,
    var rv: RecyclerView,
) {
    lateinit var iNekoAdapter: RecyclerView.Adapter<out RecyclerView.ViewHolder>
}
```

那么子类就可以出来了，实现adapter所需的各种方法

```kotlin
sealed class BaseConfig<T : Any>(
    context: Context,
    rv: RecyclerView,
) : IConfig(context, rv), LifecycleEventObserver {
    private var mItemViewDelegateManager = ItemViewDelegateManager<T>()//管理itemview相关配置

    //动画配置
    protected val animConfig: AnimConfig by lazy { AnimConfig() }
    var layoutManager: RecyclerView.LayoutManager = context.linear()
    var mDatas: MutableList<T> = mutableListOf()
	var itemClickListener: ItemClickListener? = null
    var itemLongClickListener: ItemLongClickListener? = null
   
    //创建viewholder
    internal fun createHolderInternal(parent: ViewGroup, layoutId: Int): BaseViewHolder {
        //从mItemViewDelegateManager中获取ItemViewDelegate，然后创建viewholder
        。。。省略
    }
    
    //绑定数据
    internal fun bindData(holder: BaseViewHolder, position: Int){
        //从mItemViewDelegateManager中获取ItemViewDelegate，然后绑定数据
        。。。省略
    }
    
    //添加ItemViewDelegate
    fun addItemViews(vararg itemViewDelegates:ItemViewDelegate<T>) {
        //将itemview添加进管理器
        itemViewDelegates.forEach {
            mItemViewDelegateManager.addDelegate(it)
        }
    }
    
    //添加ItemViewDelegate
    fun addItemView(
        layoutId: Int,
        type: Int,
        dataConvert: (holder: BaseViewHolder, data: T, position: Int) -> Unit
    ) {
        val itemview: ItemViewDelegate<T> = object : ItemViewDelegate<T>(layoutId) {
            override fun convert(holder: BaseViewHolder, data: T, position: Int) {
                dataConvert(holder, data, position)
            }
        }
        mItemViewDelegateManager.addDelegate(type, itemview)
    }
    。。。。。省略
}
```

那么，ItemViewDelegateManager做了什么？

很简单，就是ItemViewDelegate的存储，增删查改，调用ItemViewDelegate的数据绑定等操作。

```kotlin
例如查找viewholder的viewtype

val delegatesCount = delegates.size()//获取ItemViewDelegate数组的大小
for (i in delegatesCount - 1 downTo 0) {
     val delegate: ItemViewDelegate<T> = delegates.valueAt(i)获取ItemViewDelegate
     if (delegate.isForViewType(data, position)) {
	     //如果此delegate是与data或pos对应显示的ViewHolder，返回delegate的key，即viewType
         return delegates.keyAt(i)
     }
}

例如查找获取ItemViewDelegate，并调用它的convert方法，将数据绑定到viewholder
val delegatesCount = delegates.size()
for (i in 0 until delegatesCount) {
	 val delegate: ItemViewDelegate<T> = delegates.valueAt(i)
     if (delegate.isForViewType(data, position)) {
         delegate.convert(holder, data, position)
         return
     }            
}
```

最后，再加一个方法，把他们连贯起来，就得到了开头的效果

```
inline fun <T : Any> Context.neko(
    recyclerView: RecyclerView,
    configBlock: NekoAdapterConfig<T>.() -> Unit
): NekoAdapterConfig<T> {
    val config = NekoAdapterConfig<T>(this, recyclerView)
    val a = NekoAdapter(config)
    config.iNekoAdapter = a
    config.nekoAdapter = a
    config.configBlock()
    recyclerView.layoutManager = config.layoutManager
    return config
}
```



**就这么简单？流程呢？**

在一开始，在dsl中做了rv的各项配置，以及调用addSingleItemView或是addItemViews的方法，它的作用就是向config中的mItemViewDelegateManager添加描述了viewholder的ItemViewDelegate。至此，rv的配置写好了。

之后，setAdapter被触发，上面的nekoAdapter将工作委托给了config类，config类则跟mItemViewDelegateManager交互，查询viewtype，获取ItemViewDelegate，以及根据ItemViewDelegate创建viewholder和绑定数据等。

整个流程结束。



结束了吗？没有。

根据上面的思路，可以如法炮制，简化listAdapter，pagingadapter等。

接下来就是如何实现的添加header和footer，以及状态页。

### 动画

在Adapter中，有个onViewAttachedToWindow方法，即itemview被添加到window,可以被看到。从这个方法中可以从这里给itemview添加动画效果

```kotlin
val animator = ObjectAnimator.ofFloat(itemView, "alpha", mFrom, 1f)
    animator.duration = duration
    animator.interpolator = interpolator
animator.start()
```



### header&footer

其实在PagingAdapter中，谷歌就实现了管理和显示加载状态的功能。

例如官网上所述：

Paging 库提供了另一个名为 [`LoadStateAdapter`](https://developer.android.google.cn/reference/kotlin/androidx/paging/LoadStateAdapter?hl=zh-cn) 的列表适配器，用于直接在显示的分页数据列表中呈现加载状态。您可以通过此适配器获取列表的当前加载状态，将该状态传递给显示该信息的自定义 ViewHolder。

首先，创建一个 ViewHolder 类，用于保留对屏幕上的加载视图和错误视图的引用。创建一个接受 `LoadState` 作为参数的 `bind()` 函数。此函数应根据加载状态参数切换视图可见性：

```kotlin
class LoadStateViewHolder(
  parent: ViewGroup,
  retry: () -> Unit
) : RecyclerView.ViewHolder(
  LayoutInflater.from(parent.context)
    .inflate(R.layout.load_state_item, parent, false)
) {
  private val binding = LoadStateItemBinding.bind(itemView)
  private val progressBar: ProgressBar = binding.progressBar
  private val errorMsg: TextView = binding.errorMsg
  private val retry: Button = binding.retryButton
    .also {
      it.setOnClickListener { retry() }
    }

  fun bind(loadState: LoadState) {
    if (loadState is LoadState.Error) {
      errorMsg.text = loadState.error.localizedMessage
    }

    progressBar.isVisible = loadState is LoadState.Loading
    retry.isVisible = loadState is LoadState.Error
    errorMsg.isVisible = loadState is LoadState.Error
  }
}
```

创建一个实现 `LoadStateAdapter` 的类，并定义 [`onCreateViewHolder()`](https://developer.android.google.cn/reference/kotlin/androidx/paging/LoadStateAdapter?hl=zh-cn#onCreateViewHolder(android.view.ViewGroup,androidx.paging.LoadState)) 和 [`onBindViewHolder()`](https://developer.android.google.cn/reference/kotlin/androidx/paging/LoadStateAdapter?hl=zh-cn#onBindViewHolder(androidx.recyclerview.widget.RecyclerView.ViewHolder,androidx.paging.LoadState)) 方法：这些方法会创建自定义 ViewHolder 的一个实例，并绑定关联的加载状态。

```
// Adapter that displays a loading spinner when
// state is LoadState.Loading, and an error message and retry
// button when state is LoadState.Error.
class ExampleLoadStateAdapter(
  private val retry: () -> Unit
) : LoadStateAdapter<LoadStateViewHolder>() {

  override fun onCreateViewHolder(
    parent: ViewGroup,
    loadState: LoadState
  ) = LoadStateViewHolder(parent, retry)

  override fun onBindViewHolder(
    holder: LoadStateViewHolder,
    loadState: LoadState
  ) = holder.bind(loadState)
}
```

* 在页眉或页脚中显示加载状态

如需在页眉和页脚中显示加载进度，请从 `PagingDataAdapter` 对象调用 [`withLoadStateHeaderAndFooter()`](https://developer.android.google.cn/reference/kotlin/androidx/paging/PagingDataAdapter?hl=zh-cn#withloadstateheaderandfooter) 方法：

```kotlin
pagingAdapter
  .withLoadStateHeaderAndFooter(
    header = ExampleLoadStateAdapter(adapter::retry),
    footer = ExampleLoadStateAdapter(adapter::retry)
  )
```

既然状态页面也是由适配器和viewholder实现的，那么，`withLoadStateHeaderAndFooter`是怎么实现的呢？

看源码：

```kotlin
fun withLoadStateHeaderAndFooter(
        header: LoadStateAdapter<*>,
        footer: LoadStateAdapter<*>
    ): ConcatAdapter {
        addLoadStateListener { loadStates ->
            header.loadState = loadStates.prepend
            footer.loadState = loadStates.append
        }
        return ConcatAdapter(header, this, footer) 
    }
```

从最后一行可以得知，用了ConcatAdapter，把header,content,footer依次连接起来了。

到这里也就足够了，不用去探究分页适配器内部如何实现的上拉和下拉，分页加载等内容了，我们可以使用相同的思路，利用ConcatAdapter把LoadStateAdapter跟普通的适配器连接起来，然后自己实现一套上拉和下拉的判断，以及触发状态修改和显示逻辑。

1. 先写一个类，用来持有header、footer和内容的adapter，以及当触发加载状态时做出处理的函数类型变量

```kotlin
class NekoAdapterLoadStatusWrapperUtil(
    val rv: RecyclerView,
    //需要添加footer或header的原始adapter
    val adapter: Adapter<out RecyclerView.ViewHolder>,
    val context: Context
) {
    internal var header: NekoPaging3LoadStatusAdapter? = null
    internal var footer: NekoPaging3LoadStatusAdapter? = null

    //给普通adapter通过使用concatAdapter的方式添加header和footer
    lateinit var concatAdapter: ConcatAdapter
    var whenEnd: (() -> Unit)? = null
    var whenTop: (() -> Unit)? = null
    var whenNotFull: (() -> Unit)? = null
    
}
```

2. 在这个类里需要有创建header和footer的方法

```kotlin
 fun withFooter(block: Paging3LoadStatusConfig.() -> Unit) {
        val tmp = Paging3LoadStatusConfig()
        tmp.block()
        footer = NekoPaging3LoadStatusAdapter(tmp)
}
```

* 这里的Paging3LoadStatusConfig和NekoPaging3LoadStatusAdapter，还是跟开头一个套路。而且，NekoPaging3LoadStatusAdapter就是那个继承自LoadStateAdapter，分页库提供头尾布局状态显示的类。

3. 对rv添加滑动监听，判断滑动，并触发whenEnd、whenTop等处理滑动状态，

首先，在滑动到底部时，如何显示footer？修改LoadStateAdapter中的loadState变量即可自动显示

第二，滑动监听，继承自`RecyclerView.OnScrollListener`，直接通过rv的addOnScrollListener方法进行监听

```kotlin
abstract class RecyclerViewScrollListener(rv: RecyclerView) : RecyclerView.OnScrollListener() {
    //第一个可见项
    private var firstVisiblePosition: Int = -1

    // 最后一个完全可见项的位置
    private var lastCompletelyVisibleItemPosition = 0

    // 最后几个完全可见项的位置（瀑布式布局会出现这种情况,需要单独处理，找出最大的那个可见位置）
    private var lastCompletelyVisiblePositionList: IntArray? = null
    private var firstCompletelyVisiblePositionList: IntArray? = null
   

    /**
     * dx > 0 时为手指向左滚动,列表滚动显示右面的内容
     * dx < 0 时为手指向右滚动,列表滚动显示左面的内容
     * dy > 0 时为手指向上滚动,列表滚动显示下面的内容
     * dy < 0 时为手指向下滚动,列表滚动显示上面的内容
     */
    override fun onScrolled(recyclerView: RecyclerView, dx: Int, dy: Int) {
        val layoutManager = recyclerView.layoutManager
        // 找到第一个和最后一个完全可见项的位置
        if (layoutManager is StaggeredGridLayoutManager) {
            val manager: StaggeredGridLayoutManager = layoutManager
            if (lastCompletelyVisiblePositionList == null) {
                lastCompletelyVisiblePositionList = IntArray(manager.spanCount)
            }
            if (firstCompletelyVisiblePositionList == null) {
                firstCompletelyVisiblePositionList = IntArray(manager.spanCount)
            }
            manager.findFirstCompletelyVisibleItemPositions(firstCompletelyVisiblePositionList)
            manager.findLastCompletelyVisibleItemPositions(lastCompletelyVisiblePositionList)
            lastCompletelyVisibleItemPosition = getMaxPosition(lastCompletelyVisiblePositionList!!)
            firstVisiblePosition = getMinPosition(firstCompletelyVisiblePositionList!!)
        } else if (layoutManager is GridLayoutManager) {
            firstVisiblePosition = layoutManager.findFirstCompletelyVisibleItemPosition()
            lastCompletelyVisibleItemPosition =
                layoutManager.findLastCompletelyVisibleItemPosition()
        } else if (layoutManager is LinearLayoutManager) {
            firstVisiblePosition = layoutManager.findFirstCompletelyVisibleItemPosition()
            lastCompletelyVisibleItemPosition =
                layoutManager.findLastCompletelyVisibleItemPosition()
        } else {
            throw RuntimeException("Unsupported LayoutManager.")
        }
    }

    private fun getMinPosition(positions: IntArray): Int {
        var min = positions[0]
        for (i in 1 until positions.size) {
            if (positions[i] < min) {
                min = positions[i]
            }
        }
        return min
    }

    private fun getMaxPosition(positions: IntArray): Int {
        var max = positions[0]
        for (i in 1 until positions.size) {
            if (positions[i] > max) {
                max = positions[i]
            }
        }
        return max
    }


    override fun onScrollStateChanged(recyclerView: RecyclerView, newState: Int) {
        super.onScrollStateChanged(recyclerView, newState)
        if (newState == RecyclerView.SCROLL_STATE_IDLE) {
            val layoutManager = recyclerView.layoutManager
            val itemCount = layoutManager!!.itemCount
            if (firstVisiblePosition != 0 || lastCompletelyVisibleItemPosition != itemCount - 1) {
                //可滑动，满一屏
                if (recyclerView.isSlideToBottom() || recyclerView.isSlideToRight()) {
                    onScrollToDataEnd()
                }
                if (recyclerView.isSlideToTop() || recyclerView.isSlideToLeft()) {
                    onScrollToDataStart()
                }
            } else {
                onDataNotFull()
            }
        }
    }

    /**
     * 滑动到数据列表的最后一项
     */
    abstract fun onScrollToDataEnd()

    /**
     * 滑动到数据列表的开始
     */
    abstract fun onScrollToDataStart()

    /**
     * 数据不满一瓶，滑动时触发
     */
    abstract fun onDataNotFull()
}

/**
 * @return true:手指向右滑动，列表向右移动，到达左侧的“底部”
 */
fun RecyclerView.isSlideToLeft(): Boolean {
    return !canScrollHorizontally(-1)
}

/**
 * @return true:手指向左滑动，列表向左移动，右侧到达“底部”
 */
fun RecyclerView.isSlideToRight(): Boolean {
    return !canScrollHorizontally(1)
}

/**
 * true:到达底部
 */
fun RecyclerView.isSlideToBottom(): Boolean {
    return !canScrollVertically(1)
}

/**
 * true：到达顶部
 */
fun RecyclerView.isSlideToTop(): Boolean {
    return !canScrollVertically(-1)
}
```

获取第一个和最后一个可见项的位置，如果第一个可见项位置不是0，最后一个位置不是itemCount - 1，再通过rv的canScrollVertically或canScrollHorizontally方法判断是否可继续滑动，就可以获知到达了顶部还是底部。

不过这样的方式我认为还是不够完善，有待改进。

完整的串起来，就是把头尾布局和内容利用concatadapter连接起来，给rv设置滑动监听，并在满足条件时调用我们的相应匿名函数，然后修改stateAdapter的loadState。



### 拖拽和侧滑

实现的效果

```kotlin
rv.attachDragListener {
    //监听移动
    this.dragSwapListener =
        DragPosListener { source: Int, target: Int, sourceAbsolutePosition: Int, targetAbsolutePosition: Int ->
            Log.d(tag, "source1:$source,target1:$target")
        }
    //移动结束
    this.clearViewListener =
        DragPosListener { source: Int, target: Int, sourceAbsolutePosition: Int, targetAbsolutePosition: Int ->
            Log.d(tag, "source2:$source,target2:$target")
        }
    //监听侧滑
    useSlideSwiped = true
    this.slideSwipedListener =
        SlideSwipedPosListener { target: Int, absoluteAdapterPosition: Int ->
            Log.d(tag, "target3:$target")
        }
}
```

 关于拖拽和侧滑，靠ItemTouchHelper.Callback接口，然后设置给rv

来看下具体实现

```kotlin
val callback: ItemTouchHelper.Callback = object : ItemTouchHelper.Callback() {

    override fun getMovementFlags(
        recyclerView: RecyclerView,
        viewHolder: RecyclerView.ViewHolder
    ): Int {
        //这里定制可拖动的方向和侧滑方向
        //侧滑方向
        val slideSwipedFlag =
            if (touchConfig.useSlideSwiped) touchConfig.slideSwipedDirection else 0
        //拖动方向
        val dragSwapFlag: Int =
            if (touchConfig.useDragSwap) touchConfig.dragSwapDirection else 0
        return makeMovementFlags(dragSwapFlag, slideSwipedFlag)
    }

    override fun onMove(
        recyclerView: RecyclerView,
        viewHolder: RecyclerView.ViewHolder,
        target: RecyclerView.ViewHolder
    ): Boolean {
        if (touchConfig.useDragSwap) {
            //记录下第一次滑动的位置，因为滑动过程中会反复调用这个方法，导致得到的position一直在变
            //onMove方法会被反复调用，因此视图更新放在clearView比较好
            if (isFirstMove) {
                fromPosition = viewHolder.bindingAdapterPosition
                fromAbsolutePosition = viewHolder.absoluteAdapterPosition
                isFirstMove = false
            }
           //回调我们写的接口
            touchConfig.dragSwapListener?.onSwap(
                viewHolder.bindingAdapterPosition,
                target.bindingAdapterPosition,
                viewHolder.absoluteAdapterPosition,
                target.absoluteAdapterPosition
            )
        }
        return true
    }

    override fun onSwiped(viewHolder: RecyclerView.ViewHolder, direction: Int) {
        if (touchConfig.useSlideSwiped)
                //回调我们写的接口
            touchConfig.slideSwipedListener?.onSwap(
                viewHolder.bindingAdapterPosition,
                viewHolder.absoluteAdapterPosition
            )

    }

    override fun clearView(
        recyclerView: RecyclerView,
        viewHolder: RecyclerView.ViewHolder
    ) {
        super.clearView(recyclerView, viewHolder)
        //回调我们写的接口
        touchConfig.clearViewListener?.onSwap(
            fromPosition,
            viewHolder.bindingAdapterPosition,
            fromAbsolutePosition,
            viewHolder.absoluteAdapterPosition
        )
        isFirstMove = true
    }
}
val itemTouch = ItemTouchHelper(callback)
itemTouch.attachToRecyclerView(recyclerView)
```

## 状态页

状态页的实现，其实就一句话：对于rv，我们调用setAdapter后，会显示数据。那么，当重新调用setAdapter，给rv设置另一个adapter后，就会显示新的内容。

先来定义页面状态：

```kotlin
enum class PageStateTypes(val i: Int) {
    Empty(1), Loading(2), Error(3),
}
```

对于状态页的实现，先写一个adapter，令其持有的数据列表size为1，内容就是PageStateTypes。并且，会根据PageStateTypes生成不同的viewholder，也就是不同的状态页。但是，有一种情况不一样，就是显示内容，我们不需要修改状态，不需要更新数据，只需要调用setAdapter换上内容的adapter即可完成内容和状态页的切换。

```kotlin
//持有页面状态和对应布局，在oncreateViewholder和绑定数据时备用
private val statusViewArr: SparseArrayCompat<PageStateWrapperView> = SparseArrayCompat()

//size为1，数据就是页面状态
internal var mDatas: MutableList<PageStateTypes> = mutableListOf(PageStateTypes.Empty)
//设置空布局
    override fun setEmpty(layoutId: Int, block: PageStateItemDelegate): IWrapper {
       
        statusViewArr[PageStateTypes.Empty] = PageStateWrapperView(layoutId, block)
        return this
    }
//。。。省略

//更新数据集，adapter更新，达到切换状态页
fun showEmpty(): IWrapper {
        recyclerView.adapter = stateWrapperAdapter
        mDatas = mutableListOf(PageStateTypes.Empty)
        stateWrapperAdapter.notifyItemChanged(0)
        return this
    }
//显示内容，直接换adapter
fun showContent(): IWrapper {
        recyclerView.adapter = beWrappedAdapter
        return this
    }
```

地址：[Knightwood/RecyclerViewNeko: 一个简化recyclerview使用的库，类似声明式写法的尝试。 (github.com)](https://github.com/Knightwood/RecyclerViewNeko)