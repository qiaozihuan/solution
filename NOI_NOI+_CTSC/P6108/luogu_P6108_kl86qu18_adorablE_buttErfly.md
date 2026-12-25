小清新推式题！

令 $x=v_{l:r}$。

$$\begin{aligned}
s^2&=E(x^2)-E^2(x)\\&=\frac{n-1}{n^2}(\sum x^2)-\frac{2}{n^2}\sum\limits_{i\not=j}x_ix_j
\end{aligned}$$

以下 $n=r-l+1$。

~~啊你不会又要推吧？！~~

~~是的你猜对了！~~

然后让我们瞅一眼单次询问答案：

$$\begin{aligned}\sum\limits_{S\in {\{1:n\}}}s^2_S&=\sum\limits_{S\in {\{1:n\}}}\frac{|S|-1}{|S|^2}(\sum\limits_{i\in S} x_i^2)-\frac{2}{|S|^2}\sum\limits_{i\in S,i\not=j}x_ix_j\\&=(\sum\frac{(i-1){n-1\choose i-1}}{i^2})(\sum x^2)-2(\sum\frac{n-2\choose i-2}{i^2})(\sum\limits_{i\not=j}x_ix_j)\\&=(\sum\frac{(n-1){n-2\choose i-2}}{i^2})(\sum x^2)-2(\sum\frac{n-2\choose i-2}{i^2})(\sum\limits_{i\not=j}x_ix_j)\\&=\sum\frac{n-2\choose i-2}{i^2}(n\sum x^2-(\sum x)^2)\end{aligned}$$

呼，推完了。

需要维护的后两个东西都很 trival，主要是求 $\sum\limits_{i=2}^k\frac{k-2\choose i-2}{i^2}$。

~~啊你不会双要推吧？！~~

~~是的你猜对了！~~

$$\begin{aligned}\sum\frac{k-2\choose i-2}{i^2}&=\sum\frac{{n\choose i}{i\choose2}}{i^2{n\choose2}}\\&=\sum\frac{(i-1)n\choose i}{in(n-1)}\\&=\frac{2^n-1-\sum\frac{n\choose i}{i}}{n(n-1)}\end{aligned}$$

需要维护的其他东西都很 trival，主要是求 $a_n=\sum\frac{n\choose i}{i}$。

~~啊你不会叒要推吧？！~~

~~是的你猜对了！~~

$$\begin{aligned}a_n-a_{n-1}&=\frac{1}{n}+\sum\limits_{i=1}^{n-1}\frac{{n\choose i}-{n-1\choose i}}{i}\\&=\frac{1}{n}+\sum\limits_{i=1}^{n-1}\frac{n-1\choose i-1}{i}\\&=\frac{1}{n}+\sum\limits_{i=1}^{n-1}\frac{n\choose i}{n}\\&=\frac{1+\sum\limits_{i=1}^{n-1}{n\choose i}}{n}\\&=\frac{2^n-1}{n}\end{aligned}$$

于是最后答案就是 $\frac{2^n-1-(a_n:a_n=a_{n-1}+\frac{2^n-1}{n})}{n(n-1)}(n\sum x^2-(\sum x)^2)$。

很史的一个东西，但不管怎么样我们做完了。

细节就是线段树 $6\times10^6$ 会炸，改成 $5\times10^6$ 即可。

代码：

```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5000005,mod=998244353;
int n,m,idx,rt,a[N],iv[N],lc[N],rc[N],ln[N],sq[N],lz[N],pw[N];
void pushup(int u)
{
	ln[u]=(ln[lc[u]]+ln[rc[u]])%mod;
	sq[u]=(sq[lc[u]]+sq[rc[u]])%mod;
}
void pushlazy(int &u,int w,int l,int r)
{
	if(!u)u=++idx;
	(sq[u]+=(w*w%mod*(r-l+1)%mod+2*w%mod*ln[u]%mod)%mod)%=mod;
	(ln[u]+=w*(r-l+1)%mod)%=mod;
	(lz[u]+=w)%=mod;
}
void pushdown(int u,int l,int r)
{
	int mid=l+r>>1;
	pushlazy(lc[u],lz[u],l,mid);
	pushlazy(rc[u],lz[u],mid+1,r);
	lz[u]=0;
}
void update(int &u,int l,int r,int L,int R,int w)
{
	if(!u)u=++idx;
	if(L<=l&&r<=R)
	{
		pushlazy(u,w,l,r);
		return;
	}
	if(r<L||l>R)return;
	pushdown(u,l,r);
	int mid=l+r>>1;
	update(lc[u],l,mid,L,R,w);
	update(rc[u],mid+1,r,L,R,w);
	pushup(u);
}
int query1(int &u,int l,int r,int L,int R)
{
	if(!u)u=++idx;
	if(L<=l&&r<=R)return ln[u];
	if(r<L||l>R)return 0;
	pushdown(u,l,r);
	int mid=l+r>>1;
	return (query1(lc[u],l,mid,L,R)+query1(rc[u],mid+1,r,L,R))%mod;
}
int query2(int &u,int l,int r,int L,int R)
{
	if(!u)u=++idx;
	if(L<=l&&r<=R)return sq[u];
	if(r<L||l>R)return 0;
	pushdown(u,l,r);
	int mid=l+r>>1;
	return (query2(lc[u],l,mid,L,R)+query2(rc[u],mid+1,r,L,R))%mod;
}
signed main()
{
	#ifndef ONLINE_JUDGE
	freopen("rprsvq.in","r",stdin);
	freopen("rprsvq.out","w",stdout);
	#endif
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	iv[0]=iv[1]=a[1]=pw[0]=1;
	for(int i=2;i<=n;i++)iv[i]=(mod-mod/i)*iv[mod%i]%mod;
	for(int i=1;i<=n;i++)pw[i]=pw[i-1]*2%mod;
	for(int i=2;i<=n;i++)a[i]=(a[i-1]+(pw[i]-1)*iv[i]%mod)%mod;
	for(int i=1,op,l,r,w,t1,t2,t3;i<=m;i++)
	{
		cin>>op>>l>>r;
		if(op==1)
		{
			cin>>w;
			update(rt,1,n,l,r,w);
		}
		else
		{
			t1=query1(rt,1,n,l,r);
			t2=query2(rt,1,n,l,r);
			t3=(pw[r-l+1]-1-a[r-l+1])%mod*iv[r-l+1]%mod*iv[r-l]%mod;\
			if(l==r)cout<<"0\n";
			else cout<<(t3*((r-l+1)*t2%mod-t1*t1%mod)%mod+mod)%mod<<'\n';
		}
	}
}
```

[zyb](https://www.luogu.com.cn/user/681764)txdy！
