考虑答案的下界是多少，由于两个串的 $1$ 只会匹配 $KL$ 次，那么答案下界就是 $ans = \displaystyle \bigg\lceil \frac{KL}{n} \bigg\rceil$，那么知道这个下界就容易构造了，第一个串构造 $S_i = [i \le K]$ 即可，第二个串构造 $T_i = \displaystyle \min\bigg(\frac{ans \times i}{K},L\bigg) - \min\bigg(\frac{ans \times (i-1)}{K},L\bigg)$ 即可。

```cpp
ll n,m,k;
void solve()
{
    cin>>n>>m>>k;
    ll ans=(m*k+n-1)/n;
    cout<<ans<<endl;
    forl(i,1,n) cout<<(i<=m);
    cout<<endl;
    forl(i,1,n) cout<<min(i*ans/m,k)-min((i-1)*ans/m,k);
    cout<<endl;
}
```
