## 概述    
转载来自：[js数据结构和算法（一）概述](https://segmentfault.com/a/1190000000679870)    
我们把数据结构分为逻辑结构和物理结构。  

**逻辑结构**：是指数据对象中数据元素之间的相互关系，也是我们今后最需要关注和讨论的问题。 
 
**物理结构**：是指数据的逻辑结构在计算机中的存储形式。  

常用的数据结构有：`数组，队列（queue），堆（heap）,栈（stack），链表（linked list ），树（tree），图（graph）和散列表（hash）`

栈（stack）：运算只在表的一端进行；队列（Queue）：运算只在表的两端进行。

队列（queue）是只允许在一端进行插入操作，而在另一端进行删除操作的线性表。

与栈相反，队列是一种先进先出（First In First Out, FIFO）的线性表。

与栈相同的是，队列也是一种重要的线性结构，实现一个队列同样需要顺序表或链表作为基础。

## 学习JavaScript数据结构与算法（一）：栈与队列   
[学习JavaScript数据结构与算法（一）：栈与队列](https://segmentfault.com/a/1190000004305771)

## 学习JavaScript数据结构与算法（二）：链表   
[学习JavaScript数据结构与算法（二）：链表](https://segmentfault.com/a/1190000004312208)   

## 学习JavaScript数据结构与算法（三）：集合   
[学习JavaScript数据结构与算法（三）：集合](https://segmentfault.com/a/1190000004317544)    

## 学习JavaScript数据结构与算法（四）：二叉搜索树   
[学习JavaScript数据结构与算法（四）：二叉搜索树](https://segmentfault.com/a/1190000004334208)

## javascript 数组二分查找   
[javascript 数组二分查找](http://www.zuojj.com/archives/322.html)
<pre>
/**
 * [binarySearch 二分查找]
 * @param  {[type]} value      [查找元素]
 * @param  {[type]} arr        [数组]
 * @param  {[type]} startIndex [开始索引]
 * @param  {[type]} endIndex   [结束索引]
 * @return {[type]}            [返回查找元素的索引]
 */
function binarySearch(value,arr,startIndex,endIndex) {
	if(!value|| !(arr instanceof Array)) return;

	var len        = arr.length,
		startIndex = typeof startIndex === "number" ? startIndex : 0,
		endIndex   = typeof endIndex   === "number" ? endIndex   : len-1,
		midIndex   = Math.floor((startIndex + endIndex) / 2),
		midval     = arr[midIndex];

	if(startIndex > endIndex) return ;

	if(midval === value){
		return midIndex;
	}else if (midval > value) {
		return binarySearch(value, arr, startIndex, midIndex - 1);
	}else {
		return binarySearch(value, arr, midIndex + 1, endIndex);
	}
}
console.log(binarySearch(3,[1,2,3,4,5,6,7]));//2
</pre>