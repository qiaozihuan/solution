树上带修莫队模板，比糖果公园还好写。

题目要求询问一条链的颜色数和修改单点颜色。  
单点改和询问链的颜色数显然是树上带修莫队可以做到的。

那么显然就是模板，直接拉到括号序上跑带修莫队。每个询问固定一点是根，那么括号序上每个询问左端点 $l$ 固定为 $1$。于是只移动 $r$ 和 $t$ 两个指针，$m$ 与 $n$ 比较同阶，复杂度为 $O(n\sqrt{n})$。

注意颜色是边上的。？

::::success[code]
```cpp
/*
——我们的时间，就这样开始了。
海风吹拂着面颊……纯白色的羽毛从天空中降下。

我们手牵着手仰望着天空，立下要去恋爱的誓言————
*/
#include<bits/stdc++.h>
//#pragma GCC optimize(1,2,3,"Ofast","inline")
#define min(a,b) (a<b?a:b)
#define max(a,b) (a>b?a:b)
#define fi first
#define se second 
#define inf 2000000000
using namespace std;
inline int read(){
	int x=0,f=1;char ch=getchar();
	for(;ch<'0'||ch>'9';ch=getchar())if(ch=='-')f=-1;
	for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<3)+(x<<1)+(ch^48);
	return x*f;
}

int n,m,q;

vector<pair<int,int> > G[200010];
int a[200010];
int fa[200010];


int aa[200010];
inline void dfsyanse(int x,int FA,int ys){
	a[x]=ys,fa[x]=FA;
	aa[x]=a[x];
	for(int i=0;i<G[x].size();i++){
		if(G[x][i].fi==FA)continue;
		dfsyanse(G[x][i].fi,x,G[x][i].se);
	}
}
int dfn[200010],cnt=0;
int in[100010],out[100010];
inline void dfs1(int x,int FA){
	dfn[++cnt]=x,in[x]=cnt;
	for(int i=0;i<G[x].size();i++){
		int y=G[x][i].fi;
		if(y==FA)continue;
		dfs1(y,x);
	}
	dfn[++cnt]=x,out[x]=cnt;
}
struct rode{int u,v,w;}rr[200010];

struct C{int x,y,z;}c[200010];
int lc;
struct Q{int r,t,id;}qs[200010];
int lq;
int s[200010],v[200010];
int as[200010];
int B,bel[400010];

inline bool cmp(Q x,Q y){
	if(bel[x.r]!=bel[y.r])return x.r<y.r;
	if(bel[x.r]&1)return x.t>y.t;
	return x.t<y.t;
}

signed main(){
	n=read(),m=read(),q=read();
	for(int i=1;i<n;i++){
		int x=read(),y=read(),z=read();
		rr[i]={x,y,z};
		G[x].push_back({y,z});G[y].push_back({x,z});
	}
	dfsyanse(1,0,0);
	dfs1(1,0);
	for(int i=1;i<=q;i++){
		char opt;
		cin>>opt;
		if(opt=='Z'){
			int x=read();
			qs[++lq]={in[x],lc,lq};
		}
		else {
			int x=read(),y=read();
			if(rr[x].u==fa[rr[x].v])x=rr[x].v;
			else x=rr[x].u;
			c[++lc]={x,y,aa[x]};
			aa[x]=y;
		}
	}
	B=sqrt(2*n);
	for(int i=1;i<=2*n;i++)bel[i]=(i-1)/B+1;
//	sort(qs+1,qs+lq+1,cmp);
	int r=0,t=0;
	int ans=0;
	for(int i=1;i<=lq;i++){
		while(r<qs[i].r){
			r++;
			int x=dfn[r];
			v[x]^=1;
			if(v[x]){
				s[a[x]]++;
				if(s[a[x]]==1)ans++;
			}
			else {
				s[a[x]]--;
				if(s[a[x]]==0)ans--;
			}
		}
		while(r>qs[i].r){
			int x=dfn[r];
			v[x]^=1;
			if(v[x]){
				s[a[x]]++;
				if(s[a[x]]==1)ans++;
			}
			else {
				s[a[x]]--;
				if(s[a[x]]==0)ans--;
			}
			r--;
		}
		while(t<qs[i].t){
			t++;
			int x=c[t].x,y=c[t].y;
			if(!v[x]){a[x]=y;continue;}
			s[a[x]]--;
			if(s[a[x]]==0)ans--;
			a[x]=y;
			s[a[x]]++;
			if(s[a[x]]==1)ans++;
		}
		while(t>qs[i].t){
			int x=c[t].x,y=c[t].z;
			if(!v[x]){a[x]=y;t--;continue;}
			s[a[x]]--;
			if(s[a[x]]==0)ans--;
			a[x]=y;
			s[a[x]]++;
			if(s[a[x]]==1)ans++;
			t--;
		}
		as[qs[i].id]=ans-1;
	}
	for(int i=1;i<=lq;i++)cout<<as[i]<<'\n';
	return 0;
}




```

::::
