考虑每次跑最短路的过程，每次松弛一个点，让两个人都把最小的距离发给对面，如果两边对不上，就再发一下编号即可确定最小节点，但是这样次数会有点爆，记一下之前的距离 $dis$，那么此时距离和之前距离一定不超过边权，于是减去原距离后再传输即可，次数为 $(2 \log V + \log n)n$，其中 $V$ 为值域，可以通过此题。

```cpp
#include <vector>
void InitA(int, int, std::vector<int>, std::vector<int>, std::vector<int>);
void ReceiveA(bool);
std::vector<int> Answer();
void SendA(bool);
void InitB(int, int, std::vector<int>, std::vector<int>, std::vector<int>);
void ReceiveB(bool);
void SendB(bool);
#include<bits/stdc++.h>
using namespace std;
//#define map unordered_map
#define re register
#define ll int
#define cll const ll
#define forl(i,a,b) for(re ll (i)=(a);i<=(b);(i)++)
#define forr(i,a,b) for(re ll (i)=(a);i>=(b);(i)--)
#define forll(i,a,b,c) for(re ll (i)=(a);i<=(b);(i)+=(c))
#define forrr(i,a,b,c) for(re ll (i)=(a);i>=(b);(i)-=(c))
#define forL(i,a,b,c) for(re ll (i)=(a);((i)<=(b)) && (c);(i)++)
#define forR(i,a,b,c) for(re ll (i)=(a);((i)>=(b)) && (c);(i)--)
#define forLL(i,a,b,c,d) for(re ll (i)=(a);((i)<=(b)) && (d);(i)+=(c))
#define forRR(i,a,b,c,d) for(re ll (i)=(a);((i)>=(b)) && (d);(i)-=(c))
#define pii pair<ll,ll>
#define mid ((l+r)>>1)
#define lowbit(x) ((x)&-(x))
#define pb push_back
#define IOS ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
#define endl '\n'
#define QwQ return 0;
#define db long double
#define ull unsigned long long
#define lcm(x,y) (1ll*(x)/__gcd(x,y)*(y))
#define Sum(x,y) (1ll*((x)+(y))*((y)-(x)+1)/2)
#define x first
#define y second
#define aty cout<<"Yes\n";
#define atn cout<<"No\n";
#define cfy cout<<"YES\n";
#define cfn cout<<"NO\n";
#define xxy cout<<"yes\n";
#define xxn cout<<"no\n";
#define printcf(x) x?cout<<"YES\n":cout<<"NO\n";
#define printat(x) x?cout<<"Yes\n":cout<<"No\n";
#define printxx(x) x?cout<<"yes\n":cout<<"no\n";
#define maxqueue priority_queue<ll>
#define minqueue priority_queue<ll,vector<ll>,greater<ll>>
#define bug1 cout<<"bug1,AWaDa?\n";
#define bug2 cout<<"bug2,AWaDa!\n";
#define bug3 cout<<"bug3,AKTang?\n";
#define bug4 cout<<"bug4,AKTang!\n";
#define IM (ll)1e9
#define LM (ll)1e18
#define MIM (ll)-1e9
#define MLM (ll)-1e18
#define sort stable_sort
ll rd(ll&x){cin>>x;return x;}ll rd(){ll x;cin>>x;return x;}
ll pw(ll x,ll y,ll mod){if(mod==1)return 0;if(y==0)return 1;if(x==0)return 0;ll an=1,tmp=x;while(y){if(y&1)an=(an*tmp)%mod;tmp=(tmp*tmp)%mod;y>>=1;}return an;}
ll pw(ll x){return 1ll<<x;}
template<typename T1,typename T2>bool Max(T1&x,T2 y){if(y>x)return x=y,1;return 0;}template<typename T1,typename T2>bool Min(T1&x,T2 y){if(y<x)return x=y,1;return 0;}ll Ss=chrono::steady_clock::now().time_since_epoch().count();mt19937_64 Apple(Ss);ll rand_lr(ll l,ll r){return Apple()%(r-l+1)+l;}
ll n,m,k;
ll lstdis,id1,id2,opt,disa,disb,len;
vector<vector<pii>>G;
vector<ll>dis,vis;
void upd(ll x)
{
	vis[x]=1,lstdis=dis[x];
	if(++k==n)
		return ;
	for(auto i:G[x])
		Min(dis[i.x],dis[x]+i.y);
	id1=-1,disa=lstdis+511;
	forl(i,0,n-1)
		if(!vis[i] && Min(disa,dis[i]))
			id1=i;
	disa-=lstdis,opt=0,len=9,disb=0;
	forr(i,8,0)
		SendA(disa>>i&1);
}
void InitA(ll N,ll A,vector<ll>U,vector<ll>V,vector<ll>C)
{
	n=N,m=A,dis.resize(n,1e9),vis.resize(n),G.resize(n);
	forl(i,0,m-1)
		G[U[i]].pb({V[i],C[i]}),
		G[V[i]].pb({U[i],C[i]});
	dis[0]=0;
	upd(0); 
}
void ReceiveA(bool x)
{
	if(opt)
		id2=id2*2+x;
	else
		disb=disb*2+x;
	if(!--len)
	{
		if(opt)
			dis[id2]=lstdis+disb,
			upd(id2);
		else
		{
			if(disa<=disb)
			{
				forr(i,10,0)
					SendA(id1>>i&1);
				dis[id1]=lstdis+disa,
				upd(id1);
			}
			else
				opt=1,len=11,
				id2=0;
		}	
	}	
}
vector<int> Answer() { return dis; }
void upd2(ll x)
{
	vis[x]=1,lstdis=dis[x];
	if(++k==n)
		return ;
	for(auto i:G[x])
		Min(dis[i.x],dis[x]+i.y);
	id2=-1,disb=lstdis+511;
	forl(i,0,n-1)
		if(!vis[i] && Min(disb,dis[i]))
			id2=i;
	disb-=lstdis,opt=0,len=9,disa=0;
	forr(i,8,0)
		SendB(disb>>i&1);
}
void InitB(ll N,ll A,vector<ll>U,vector<ll>V,vector<ll>C)
{
	n=N,m=A,dis.resize(n,1e9),vis.resize(n),G.resize(n);
	forl(i,0,m-1)
		G[U[i]].pb({V[i],C[i]}),
		G[V[i]].pb({U[i],C[i]});
	dis[0]=0;
	upd2(0); 
}
void ReceiveB(bool x)
{
	if(opt)
		id1=id1*2+x;
	else
		disa=disa*2+x;
	if(!--len)
	{
		if(opt)
			dis[id1]=lstdis+disa,
			upd2(id1);
		else
		{
			if(disa>disb)
			{
				forr(i,10,0)
					SendB(id2>>i&1);
				dis[id2]=lstdis+disb,
				upd2(id2);
			}
			else
				opt=1,len=11,
				id1=0;
		}
	}	
}
```
