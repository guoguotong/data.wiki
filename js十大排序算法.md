## js十大排序
[js十大排序算法实现](http://www.cnblogs.com/dushao/p/6004883.html)
![](http://oe51jhwvd.bkt.clouddn.com/1.png?_=6004883)

### 冒泡排序（Bubble Sort）
`function bubbleSort(arr) {  
    var len = arr.length;  
    for (var i = 0; i < len; i++) {  
        for (var j = 0; j < len - 1 - i; j++) {  
            if (arr[j] > arr[j+1]) {        //相邻元素两两对比  
                var temp = arr[j+1];        //元素交换  
                arr[j+1] = arr[j];  
                arr[j] = temp;  
            }  
        }  
    }  
    return arr;  
}`