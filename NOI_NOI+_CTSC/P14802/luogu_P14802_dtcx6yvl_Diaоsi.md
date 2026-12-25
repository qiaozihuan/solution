[Concave Hull](https://qoj.ac/contest/1817/problem/9520)

没什么好说的，求最大凹包面积。一定是最外层凸包的一条边凹进去，多条边一定不优。

不难发现凹进去的点离外凸包越近越优，因此这个点一定在内部点构成的凸包上。

求两次凸包，在外凸包上枚举边，内凸包上跑旋转卡壳求出对应三角形最小值就好。

时间复杂度 $\mathcal{O}(n\log n)$，瓶颈在排序。


```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define mp make_pair
#define pb push_back
typedef long long ll;
typedef long double ld;
using namespace std;
const int N=200010,M=2000010;
const ll INF=0x3f3f3f3f3f3f3f3f;

struct node{
	ll x,y;
	node(ll xx=0,ll yy=0){x=xx,y=yy;}
	void in(){cin>>x>>y;}
	void out(){cout<<'('<<x<<','<<y<<')'<<'\n';}
}w[N],p[N],q[N],pp[N];

node operator +(node a,node b){return node(a.x+b.x,a.y+b.y);}
node operator -(node a,node b){return node(a.x-b.x,a.y-b.y);}
ll operator *(node a,node b){return a.x*b.x+a.y*b.y;}
ll operator ^(node a,node b){return a.x*b.y-a.y*b.x;}

ll tri(node a,node b,node c){
	return abs((b-a)^(c-a));
}

bool cmp(node a,node b){return a.x!=b.x?a.x<b.x:a.y<b.y;}
bool operator ==(node a,node b){return a.x==b.x&&a.y==b.y;}

int T,cnt,tot,n,m,t,s[N],v[N];

ll ans,del;

int pre(int i){return i==1?n:i-1;}
int nxt(int i){return i==n?1:i+1;}

void solve(){
	cin>>cnt;
	ans=tot=n=m=0;
	del=INF;
	for(int i=1;i<=cnt;i++)w[i].in();
	for(int i=1;i<=cnt;i++)v[i]=0;
	sort(w+1,w+cnt+1,cmp);
	s[t=1]=1;
	for(int i=2;i<=cnt;i++){
		while(t>1&&((w[i]-w[s[t-1]])^(w[s[t]]-w[s[t-1]]))<0)t--;
		s[++t]=i;
	}
	for(int i=1;i<=t;i++)p[++n]=w[s[i]];
	for(int i=1;i<=t;i++)v[s[i]]=1;
	s[t=1]=1;
	for(int i=2;i<=cnt;i++){
		while(t>1&&((w[i]-w[s[t-1]])^(w[s[t]]-w[s[t-1]]))>0)t--;
		s[++t]=i;
	}
	for(int i=t-1;i>1;i--)p[++n]=w[s[i]];
	for(int i=1;i<=t;i++)v[s[i]]=1;
	for(int i=1;i<=cnt;i++)
		if(!v[i])pp[++tot]=w[i];
	if(!tot){
		cout<<"-1\n";
		return;
	}
	for(int i=1;i<=tot;i++)w[i]=pp[i];
	cnt=tot;
//	sort(w+1,w+cnt+1,cmp);
	s[t=1]=1;
	for(int i=2;i<=cnt;i++){
		while(t>1&&((w[i]-w[s[t-1]])^(w[s[t]]-w[s[t-1]]))<0)t--;
		s[++t]=i;
	}
	for(int i=1;i<=t;i++)q[++m]=w[s[i]];
	for(int i=1;i<=t;i++)v[s[i]]=1;
	s[t=1]=1;
	for(int i=2;i<=cnt;i++){
		while(t>1&&((w[i]-w[s[t-1]])^(w[s[t]]-w[s[t-1]]))>0)t--;
		s[++t]=i;
	}
	for(int i=t-1;i>1;i--)q[++m]=w[s[i]];
	for(int i=1;i<=n;i++)
		ans+=p[nxt(i)]^p[i];
	int j=1;
	for(int i=1;i<=m;i++)
		if(tri(q[i],p[1],p[2])<tri(q[j],p[1],p[2]))j=i;
	for(int i=1;i<=n;i++){
		while(tri(q[j==m?1:j+1],p[i],p[nxt(i)])<tri(q[j],p[i],p[nxt(i)]))j=(j==m?1:j+1);
		del=min(del,tri(q[j],p[i],p[nxt(i)]));
	}
	cout<<ans-del<<'\n';
}

int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>T;
	while(T--)solve();
	return 0;
}
```
