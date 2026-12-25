注意到，题目中 $n$ 的数据范围，可以 $O(n^2)$ 做。

## 思路

题目中有限制，$h_1$ 和 $h_n$ 不能改，设修改后数组为 $t$，所以 $t$ 要满足以下不等式：
$$\begin{cases}t_i \ge t_{i-1}-d\\t_i \le t_{i-1}+d\end{cases},\quad t_1=h_1,\ t_n=h_n$$

我们发现，对于所有 $i\in [2,n-1]$，我们都有一个上界和下界，可以先规定下界，再上调即可。

那么，我们怎么上调呢？

上调有两种情况：

1. $t_i+\Delta h\le h_i$
2. $t_i+\Delta h>h_i$

我们可以控制 $\Delta h\le h_i-t_i$，这样只需要考虑情况一，我们只需要对于所有 $i$，取个最小值就行了。

上调时，假设现在我们对 $[l,r]$ 进行操作，那么 $a_r-a_{r+1}=d+\Delta h$ 则 $a_{r+1}$ 也需要操作，同理可以推出每次上调需要对一个后缀操作。

最后算代价时，设上调次数为 $u$，下调次数为 $d$，则答案减去 $u\times \Delta h$，加上 $d\times \Delta h$，可以发现 $u$ 越大越好。

## 代码

其他实现细节见下面：

```cpp
cin>>n>>d;
for(int i=1;i<=n;i++){
    cin>>h[i];
    t[i]=(i==1?h[i]:t[i-1]-d);
}
```
输入，设 $t_i$ 为前一个下降 $d$，因为 $h_1$ 不允许修改，所以如果 $i=1$ 则直接赋值。

```cpp
if(abs(h[n]-h[1])>d*(n-1)){
    cout<<"impossible\n";
    return 0;
}
```

显然，如果 $h_n$ 与 $h_1$ 的差值大于 $d\times (n-1)$ 就无解了。

```cpp
while(h[n]!=t[n]){ //上调至两者相等, 满足条件
    int minn=1e9+7,maxn=-1e9-7,idx=n+1,s=0,minh=1e9+7;
    for(int i=n;i>1;i--){ //倒序满足后缀条件
        if(t[i]<h[i])s++,minn=min(minn,h[i]-t[i]); //记录后缀中上调的个数, 并取最小上调高度
        else s--; //减去下调个数
        if(s>maxn&&t[i]!=t[i-1]+d){ //取上调与下调之差最大值, 且当前位置不超过上界
            idx=i; //记录下位置
            minh=minn; //更新最小的 Δh
            maxn=s; //更新 maxn
        }
    }
    minh=min(minh,t[idx-1]-t[idx]+d); //不能超过上界, 与上界临界的 Δh 取 min
    for(int i=idx;i<=n;i++)t[i]+=minh; //后缀加上 Δh
}
int ans=0;
for(int i=1;i<=n;i++)ans+=abs(h[i]-t[i]); //计算答案
cout<<ans<<"\n"; //输出
return 0; //完结撒花
```
