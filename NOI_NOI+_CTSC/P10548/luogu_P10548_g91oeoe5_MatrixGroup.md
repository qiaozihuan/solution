## 题意

在一个理想的行星系中，所有行星在同一平面内围绕共同的单一母恒星作匀速圆周的公转运动，且公转方向相同（如同为逆时针）。我们定义这样的行星系的 Syzygy 指数为平均每年发生的所有（含母恒星的）朔望的稀有程度之和，其中单次朔望的稀有程度是与产生连线的**行星**数量 $x$ 有关的常数 $w_x$；如果在行星系中同时发生多个朔望但不位于同一直线上，则对每条直线上的行星分别统计稀有程度。

现有一理想的包含 $n$ 颗行星的行星系，其中从内到外第 $i$ 颗行星绕母恒星公转周期为 $t_i$ 年（根据开普勒第三定律可知 $t_i$ 单调递增）。假设存在某一时刻，所有 $n$ 颗行星位于同一条以母恒星为端点的射线上。请求出该系统的 Syzygy  指数，模 $10^9+7$。

$n\le 20,1\le t_1<t_2<\cdots<t_n\le 10^9,1\le w_i\le 10^9$。3s。

## 题解

因为 $n\le20$，可以考虑枚举在同一条直线上的行星集合。但是钦定某个集合是比恰好某个集合更好算的，所以先对 $w$ 进行二项式反演，然后对于每个集合 $S$（$|S|\ge 2$）求出 $S$ 在同一条直线上的方案数。

钦定 $S$ 在同一条直线上，因为可以是在同一侧或者不同侧，所以只需要要求对于 $i,j\in S$ 满足时间 $T$ 符合 $\dfrac{2T}{t_i}-\dfrac{2T}{t_j}=T\dfrac{2(t_i-t_j)}{t_it_j}$ 是整数，这样的话每 $t_it_j$ 年会有 $2|t_i-t_j|$ 次，换言之平均每年出现的次数为 $\dfrac{2|t_i-t_j|}{t_it_j}$。

这样我们就知道了 $|S|=2$ 的情况的求法。考虑对于一般的 $S=\{x_1,x_2,\cdots,x_k\}$，出现的年数周期是 $\{x_1,x_i\}$ 周期的 $\operatorname{lcm}$，因此只需要对 $\dfrac{2|t_{x_1}-t_{x_i}|}{t_{x_1}t_{x_i}}$ 求 $\gcd$ 即为所求。其中，有理数 $p,q$ 的 $\gcd(p,q)=r$ 为最大的正有理数 $r$ 满足存在整数 $n,m$ 使得 $p=nr,q=mr$。

我们可以预处理每一对 $(i,j)$ 预处理出 $\dfrac{2|t_i-t_j|}{t_it_j}$ 的质因数分解，这样在枚举时求 $\gcd$ 显然不会超时。

## 代码

```cpp
#include <bits/stdc++.h>
#define rep(i,n) for(int i=0,_##i##__end=int(n);i<_##i##__end;++i)
#define pb push_back
#define mp make_pair
#define fi first
#define se second
typedef long long ll;
using namespace std;
const ll mod2=1000000007;
int n,t[25];
ll w[25];ll C[25][25];
vector<pair<int,int> > fact[25];
vector<pair<int,int> > cur;
map<int,int> M;
void factorize(int N)
{
	cur.clear();
	for(int i=2;i<=N/i;++i)
	{
		if(N%i==0)
		{
			int c=0;
			while(N%i==0)
			{
				++c;N/=i;
			}
			cur.pb(mp(i,c));
		}
	}
	if(N>1) cur.pb(mp(N,1));
}
vector<pair<int,int> > cur1;
void multiply(const vector<pair<int,int> >&A,const vector<pair<int,int> > &B)
{
	cur1.clear();
	int l=0,r=0;
	while(l<int(A.size())||r<int(B.size()))
	{
		if(l==int(A.size()))
		{
			cur1.pb(B[r++]);
		}
		else if(r==int(B.size()))
		{
			cur1.pb(A[l++]);
		}
		else if(A[l].fi==B[r].fi)
		{
			cur1.pb(mp(A[l].fi,A[l].se+B[r].se));
			++l;++r;
		}
		else if(A[l].fi<B[r].fi)
		{
			cur1.pb(A[l++]);
		}
		else
		{
			cur1.pb(B[r++]);
		}
	}
}
void calcgcd(const vector<pair<int,int> >&A,const vector<pair<int,int> >&B)
{
	cur1.clear();
	int l=0,r=0;
	while(l<int(A.size())||r<int(B.size()))
	{
		if(l==int(A.size()))
		{
			if(B[r].se<0)
			cur1.pb(B[r++]);
			else
			++r;
		}
		else if(r==int(B.size()))
		{
			if(A[l].se<0)
			cur1.pb(A[l++]);
			else
			++l;
		}
		else if(A[l].fi==B[r].fi)
		{
			cur1.pb(mp(A[l].fi,min(A[l].se,B[r].se)));
			++l;++r;
		}
		else if(A[l].fi<B[r].fi)
		{
			if(A[l].se<0)
			cur1.pb(A[l++]);
			else
			++l;
		}
		else
		{
			if(B[r].se<0)
			cur1.pb(B[r++]);
			else
			++r;
		}
	}
}
void calcdel(const vector<pair<int,int> >&A,const vector<pair<int,int> >&B)
{
	cur1.clear();
	int l=0,r=0;
	while(l<int(A.size())||r<int(B.size()))
	{
		if(l==int(A.size()))
		{
			cur1.pb(mp(B[r].fi,-B[r].se));r++;
		}
		else if(r==int(B.size()))
		{
			cur1.pb(A[l++]);
		}
		else if(A[l].fi==B[r].fi)
		{
			if(A[l].se!=B[r].se)
			cur1.pb(mp(A[l].fi,A[l].se-B[r].se));
			++l;++r;
		}
		else if(A[l].fi<B[r].fi)
		{
			cur1.pb(A[l++]);
		}
		else
		{
			cur1.pb(mp(B[r].fi,-B[r].se));r++;
		}
	}
}
vector<pair<int,int> > F[25][25];
vector<pair<int,int> > QWQ;
ll total;
ll qkpw(ll a,ll b)
{
	ll r=1;
	while(b)
	{
		if(b&1)r=r*a%mod2;
		a=a*a%mod2;
		b>>=1;
	}
	return r;
}
vector<pair<int,int> > CONST2;
int pq[1919810];
int main()
{
	cin>>n;
	CONST2.pb(mp(2,1));
	rep(i,n) cin>>t[i];
	for(int i=2;i<=n;++i) cin>>w[i];
	C[0][0]=1;
	for(int i=1;i<=n;++i)
	{
		C[i][0]=C[i][i]=1;
		for(int j=1;j<i;++j)
		{
			C[i][j]=C[i-1][j]+C[i-1][j-1];
			if(C[i][j]>=mod2)C[i][j]-=mod2; 
		}
	}
	rep(i,n)
	{
		factorize(t[i]);
		fact[i].swap(cur);
	}
	rep(i,n) rep(j,i)
	{
		factorize(t[i]-t[j]);
		multiply(fact[i],fact[j]);
		QWQ.swap(cur1);
		multiply(cur,CONST2);
		cur.swap(cur1);
		calcdel(cur,QWQ);
		F[i][j].swap(cur1);
		F[j][i]=F[i][j];
	}
	for(int i=3;i<=n;++i)
	{
		for(int j=2;j<i;++j)
		{
			w[i]=(w[i]-C[i][j]*w[j])%mod2;
		}
		if(w[i]<0)w[i]+=mod2;
	}
	for(int i=0;i<(1<<n);++i)
	{
		pq[i]=pq[i>>1]+(i&1);
		if((i&(i-1))!=0)
		{
			int curt=-1;
			QWQ.clear();
			bool fl=0;
			rep(j,n)
			{
				if((i>>j)&1)
				{
					if(curt==-1) curt=j;
					else if(fl==0)
					{
						QWQ=F[j][curt];fl=true;
					}
					else
					{
						calcgcd(QWQ,F[j][curt]);
						QWQ.swap(cur1);
					}
				}
			}
			ll p=1,q=1,ans;
			rep(j,QWQ.size())
			{
				int P=QWQ[j].fi,K=QWQ[j].se;
				if(K>0)
				rep(k,K) p=p*P%mod2;
				else
				rep(k,-K) q=q*P%mod2;
			}
			ans=p*qkpw(q,mod2-2)%mod2;
			total=(total+ans*w[pq[i]])%mod2;
		}
	}
	cout<<total<<endl;
	return 0;
}
```
