[**题目传送门**](https://www.luogu.com.cn/problem/P15461)

# 思路

设 $f\left(x\right)$ 为 $x$ 个当前层货币兑换后能得到的**最小总数量**，则递推关系为：
 - 边界条件：若 $x<b$，无法兑换，$f\left(x\right)=x$；
 - 递推式子：若 $x\ge b$，则 $x=q\times b+r$（$0\le r<b$），剩余 $r$ 个当前层货币，兑换得到 $q\times a$ 个下一层货币，因此 $f\left(x\right)=r+f\left(q\times a\right)$。

总递推式就为：

$$f\left(x\right)=x\bmod b+f\left(\left \lfloor \frac{x}{b}\right \rfloor\times a\right)$$

因为每次兑换的核心是净减少量：用 $b$ 个换 $a$ 个，净减少 $d=b-a$ 个货币。**最小化总数量等价于最大化总减少量**。

对于当前可兑换份数 $\left \lfloor \frac{x}{b}  \right \rfloor$（即 $x$ 中包含 $q$ 份 $b$ 个货币），我们需要批量计算多轮兑换的总减少量。

总减少量等于单次净减少量 $d$ 与总兑换份数 $e$ 的乘积。

所以最终结果为 $n-d\times e$。

# 代码

::::warning
注意看数据范围。
::::

```cpp
void solve(){
    cin>>n>>a>>b;
    if(n<b)cout<<n<<endl;
    int d=b-a,q=n/b,e=0;
    while(q>0){
        int t=(d*q+b-1)/b,k=(q-(((t-1)*b)/d+1))/t+1; // 每轮批量处理的份数t（向上取整 (d*q)/b），可批量处理的轮数k
        e+=(k*(2*q-(k-1)*t)/2); // 等差数列求和，累计兑换份数（q + (q-t) + ... + (q-(k-1)t)）
        q-=k*t; // 更新剩余可兑换份数
    }
    cout<<n-d*e<<endl;
}
```

[**AC 记录**](https://www.luogu.com.cn/record/264315188)
