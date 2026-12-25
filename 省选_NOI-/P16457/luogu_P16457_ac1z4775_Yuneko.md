由于 $n$ 末尾没有 $0$，若 $n < 10^7$ 时，将 $n$ 乘上 $10^k$ 使其在 $[10^7,10^8)$ 之间，再通过询问 $1$ 来确定 $n$ 的首位，此时我们知道 $n$ 在某一个范围 $[10^7d,10^{7}(d+1))$ 之间。

接下来我们考虑二分 $mid$ 并构造一个最小的数 $x$ 使得 $mid \times x \ge 10^{16}$，那么若 $n < mid$，则首位一定不为 $1$，否则首位一定为 $1$，可以通过二分来解决这个问题，询问次数 $1 + \log V$ 次，其中 $V = 10^7$。

```cpp
ll V=1e16;
ll ask(ll x){cout<<"? "<<x<<endl;return rd();}
bool chk(ll Mid){return ask(V/Mid+(V%Mid!=0))==1;}
void solve()
{
	ll x=ask(1),L=x*1e7,R=(x+1)*1e7-1;
	while(L<R)
	{
		ll Mid=(L+R+1)/2;
		if(chk(Mid))
			L=Mid;
		else
			R=Mid-1; 
	}
	while(L%10==0)
		L/=10;
	cout<<"! "<<L<<endl;
}
```
