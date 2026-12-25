[题目传送门](https://www.luogu.com.cn/problem/P3641)
## 思路
评测方式要注意！UOJ 要注意 int 和 long long 不能串。

以下将 `MinMax(s,t,&mn,&mx)` 简写为 $\{s,t,mn,mx\}$，变量可替换。
### 子任务 $1$（$30$ 分）
考虑每次询问两个 $a_i$。

由于 $a_i \in \{x|0\le x\le 10^{18}\}$，尝试询问 $\{0,10^{18},a_1,a_n\}$，就可以得到序列首尾元素。

由于 $\forall i\in \{x|1\le x<n\},a_i<a_{i+1}$，所以显然 $a_i$ 和 $a_j$ 是区间 $[a_{i-1}+1,a_{j+1}-1]$ 内的最大最小值。于是对于每组 $i$ 和 $j$，可以询问 $\{a_{i-1}+1,a_{j+1}-1,a_i,a_j\}$ 即可在限制内搞定。

代码内用的 $l,r$。
```cpp
if(t==1){
    MinMax(0,1e18,&a[1],&a[n]);
    int l=2,r=n-1;
    while(l<=r) MinMax(a[l-1]+1,a[r+1]-1,&a[l],&a[r]),l++,r--;
    for(int i=1;i<n;i++) ans=max(ans,a[i+1]-a[i]);
    return ans;
}
```
### 子任务 $2$（$70$ 分）
限制不容许确定所有 $a_i$。考虑直接算 $a_{i+1}-a_i$ 的贡献答案。首先还是得到 $a_1$ 和 $a_n$。当 $a_{i+1}-a_i$ 非常均匀时，也就是答案尽可能小的时候，显然 $a_i$ 之间间隔距离不大。

考虑形式分块。块长应该是 $\lceil \dfrac{a_n-a_1}{n-1} \rceil$。考虑答案的分布。

由于答案取最大值，那么显然块内不再产生答案。考虑跨块的答案。也就是当前块最小值与前一块最大值的差。贡献很好算了。
```cpp
else{
    MinMax(0,1e18,&a[1],&a[n]);
    int cnt=(a[n]-a[1]+n-2)/(n-1);
    int now=a[1]+1,last=a[1],maxx,minn;
    while(now<a[n]){
        MinMax(now,min(a[n]-1,now+cnt-1),&minn,&maxx);
        if(minn!=-1) ans=max(ans,minn-last);
        if(maxx!=-1) last=maxx;
        now+=cnt;
    }
    return max(ans,a[n]-last);
}
```
