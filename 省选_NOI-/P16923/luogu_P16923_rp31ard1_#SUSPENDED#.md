数学题。

首先考虑一个长度为 $len$ 的序列 $a$ 的期望色段数（假设这个东西为 $cnt$）。对于某个重排 $a'$，它的色段数就是 $1+\sum [a'_i\neq a'_{i+1}]$。

由期望的线性性，得：
$$E[cnt]=1+\sum E[a'_i\neq a'_{i+1}]$$

由于所有排列概率相等，所以任意两个位置相等的概率为：
$$\sum \frac{c_i}{len}\frac{c_i-1}{len-1}=\sum \frac{c_i(c_i-1)}{len(len-1)}$$

所以有：

$$E[cnt]=1+(1-\sum \frac{c_i(c_i-1)}{len(len-1)})(len-1)=1+len-\sum\frac{c_i^2}{len}$$

显然莫队维护。时间复杂度 $O(n\sqrt{n})$。

:::success[AC code]
```cpp
const int N=1e5+8;
const int mod=998244353;
int qpow(int x,int y)
{
	int res=1;
	while(y)
	{
		if(y&1) res=res*x%mod;
		x=x*x%mod;
		y>>=1;
	}
	return res;
}
int n,q,B,ans;
int a[N];
struct modui
{
	int l,r,idx;
}mo[N];
int c[N];
int qry[N];
bool cmp(modui x,modui y)
{
	if(x.l/B==y.l/B) return x.r/B<y.r/B;
	return x.l/B<y.l/B;
}
void add(int x)
{
	ans+=2*c[x]+1;
	c[x]++;
}
void del(int x)
{
	c[x]--;
	ans-=2*c[x]+1;
}
void solve()
{
	n=read();
	q=read();
	B=sqrt(n)+1;
	for(int i=1;i<=n;i++) a[i]=read(),c[a[i]]=0;
	for(int i=1;i<=q;i++) mo[i].l=read(),mo[i].r=read(),mo[i].idx=i;
	sort(mo+1,mo+q+1,cmp);
	int L=1,R=0;ans=0;
	for(int i=1;i<=q;i++)
	{
		int l=mo[i].l,r=mo[i].r;
		while(L>l) add(a[--L]);
		while(R<r) add(a[++R]);
		while(L<l) del(a[L++]);
		while(R>r) del(a[R--]);
		qry[mo[i].idx]=((R-L+2)%mod-ans%mod*qpow(R-L+1,mod-2)%mod+mod)%mod;
	}	
	for(int i=1;i<=q;i++) cout<<(qry[i]+mod)%mod<<"\n";
}
signed main()
{
	int T=read();
	while(T--) solve();
	return 0;
}

```
:::
