先把题目的伪代码翻译一下：
```cpp
int partition(int l,int r){
    int mid=a[(l+r)>>1];
    int i=l-1,j=r+1;
    while(1){
        do{i++;}while(a[i]<mid);
        do{j--;}while(a[j]>mid);
        if(i>=j) return j;
        swap(a[i],a[j]);
    }
}
void quicksort(int l,int r){
    if(l==r) return ;
    int p=partition(l,r);
    quicksort(l,p),quicksort(p+1,r);
}
```
好了，我们来证明交换次数不超过 $n\log n$。\
设 $f(n)$ 为长度为 $n$ 的最大 $cnt$。每次交换后，$i,j$ 都至少移一位，也就是说，交换的次数至多是 $i$ 移动的次数和 $j$ 移动的次数的 $\min$。那么就有
$$
f(n)=\max_{i=1}^{n-1}\min(i,n-i)+f(i)+f(n-i)
$$
这个式子就很明显了，类似启发式合并证明是 $n\log n$ 的。\
那么现在，我们就要支持求一个后缀的第一个大于等于某个数的位置和前缀最后一个小于等于某个数的位置。两者差不多，因此只讲前者求法。\
考虑线段树上二分，先递归到左儿子，若有答案直接返回，否则再去查询右儿子。\
这部分的代码：
```cpp
int firstgreater(int k,int L,int R,int x,int d){
    if(maxx[k]<d||R<x) return -1;
    if(L==R) return L;
    int ls=k<<1,rs=ls|1,mid=(L+R)>>1;
    int res=firstgreater(ls,L,mid,x,d);
    return res<0?firstgreater(rs,mid+1,R,x,d):res;
}
```
时间复杂度单次是 $O(\log n)$ 的，证明不是重点，放在下面。
:::info[时间复杂度]
最坏情况下，一定是右儿子全部包含，左儿子只包含一部分。\
左儿子的 $maxx\ge d$ 不一定有解，但右儿子是一定有解的，因此右儿子要么无解，最多 $\log$ 次，每次判断 $O(1)$；要么有解，最多 $1$ 次，每次查找 $O(\log n)$。因此这一部分的时间复杂度是 $O(\log n)$ 的。\
而左儿子最多递归 $\log$ 次，因此这一部分的时间复杂度也是 $O(\log n)$ 的。
:::
核心代码就在上面，就不放完整代码了。
