### 思路：

对于路径加、路径和、路径最大值、路径最小值可以用树剖简单维护，该题主要难点是路径翻转。

因为对于一条重链，其的搜索序是连续且单增的，考虑维护一个搜索序的平衡树，本题解使用 fhq。

翻转时，有一个重要性质：

- 绝对是翻转一条到根的路径。

- 即搜索序从上到下是绝对单调的。

即要先将每条重链需要翻转的区间提取出来，因为是从较深的点往上跳的，所以搜索序应该是从大到小的，则需要倒着处理，即由根往下处理。

将所有要翻转的区间放入一个新的平衡树种，然后将新平衡树整体翻转。

之后找到之前重链上需要填补的部分，从根往下依次插入新平衡树的前 $len$ 个元素，$len$ 需要填补的长度，然后将新平衡树的前 $len$ 个元素删去。

时间复杂度为 $O(N \log^2 N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define Add(x,y) (x+y>=mod)?(x+y-mod):(x+y)
#define lowbit(x) x&(-x)
#define full(l,r,x) for(auto it=l;it!=r;it++) (*it)=x
#define Full(a) memset(a,0,sizeof(a))
#define open(s1,s2) freopen(s1,"r",stdin),freopen(s2,"w",stdout);
using namespace std;
typedef double db;
typedef long long ll;
mt19937 R(time(0));
const ll N=5e4+10,M=15,INF=1e18;
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
char op[M];
ll n,m,x,y,w,cnt,top,rt,sum,root,root_;
ll d[N],z[N],p[N],t[N],fa[N],dfn[N];
vector<ll> E[N];
struct Node{
	ll L,R;
	ll siz;
	ll key;
	ll sum;
	ll data;
	ll Max,Min;
	ll tag1;
	bool tag2;
}X[N];
struct Segment{
	ll begin;
	ll len;
}S[N];
class Tree{
public:
	ll cnt=0; 
	inline ll newnode(ll v,ll h=0){
		++cnt;
		X[cnt].L=X[cnt].R=0;
		X[cnt].siz=1;
		X[cnt].data=X[cnt].sum=X[cnt].Max=X[cnt].Min=v;
		X[cnt].tag1=X[cnt].tag2=0;
		X[cnt].key=h+R()%500+1;
		return cnt;
	}	
	inline void pushup(ll k){
		X[k].siz=X[X[k].L].siz+1ll+X[X[k].R].siz;
		X[k].sum=X[X[k].L].sum+X[k].data+X[X[k].R].sum;
		X[k].Max=X[k].Min=X[k].data;
		if(X[k].L){
			X[k].Max=max(X[k].Max,X[X[k].L].Max);
			X[k].Min=min(X[k].Min,X[X[k].L].Min);
		}
		if(X[k].R){
			X[k].Max=max(X[k].Max,X[X[k].R].Max);
			X[k].Min=min(X[k].Min,X[X[k].R].Min);
		}
	}
	inline void add(ll k,ll v){
		if(!k)
		  return ;
		X[k].data+=v;
		X[k].Max+=v;
		X[k].Min+=v;
		X[k].tag1+=v;
		X[k].sum+=X[k].siz*v;
	}
	inline void reverse(ll k){
		if(!k)
		  return ;
		swap(X[k].L,X[k].R);
		X[k].tag2^=1ll;
	}
	inline void push_down(ll k){
		if(X[k].tag1){
			add(X[k].L,X[k].tag1);
			add(X[k].R,X[k].tag1);
			X[k].tag1=0;
		}
		if(X[k].tag2){
			reverse(X[k].L);
			reverse(X[k].R);
			X[k].tag2=0;
		}
	}
	inline void split(ll k,ll v,ll &x,ll &y){
		if(!k){
			x=y=0;
			return ;
		}
		push_down(k);
		if(X[X[k].L].siz<v){
			x=k;
			split(X[k].R,v-X[X[k].L].siz-1,X[x].R,y);
		}
		else{
			y=k;
			split(X[k].L,v,x,X[y].L);
		}
		pushup(k);
	}
	inline ll merge(ll x,ll y){
		if(!x||!y)
		  return x|y;
		if(X[x].key<X[y].key){
			push_down(x);
			X[x].R=merge(X[x].R,y);
			pushup(x);
			return x;
		}
		else{
			push_down(y);
			X[y].L=merge(x,X[y].L);
			pushup(y);
			return y;
		}
	}
	inline void build(ll &k,ll l,ll r,ll pre){
		if(l>r)
		  return ;
		ll mid=(l+r)>>1;
		k=newnode(0,pre);
		build(X[k].L,l,mid-1,X[k].key);
		build(X[k].R,mid+1,r,X[k].key);
		pushup(k);
	}
}T;
inline void add(ll u,ll v){
	E[u].push_back(v);
	E[v].push_back(u);
}
inline void dfs1(ll u,ll f){
	p[u]=1;
	for(auto v:E[u]){
		if(v==f)
		  continue;
		fa[v]=u;
		d[v]=d[u]+1;
		dfs1(v,u);
		p[u]+=p[v];
		if(p[v]>p[z[u]])
		  z[u]=v;
	}
}
inline void dfs2(ll u,ll k){
	dfn[u]=++cnt;
	t[u]=k;
	if(!z[u])
	  return ;
	dfs2(z[u],k);
	for(auto v:E[u]){
		if(v==fa[u]||v==z[u])
		  continue;
		dfs2(v,v); 
	}
}
inline void update(ll u,ll v,ll w){
	ll l,r,x,y,z;
	while(t[u]!=t[v]){
		if(d[t[u]]<d[t[v]])
		  swap(u,v);
		l=dfn[t[u]],r=dfn[u];
		T.split(root,r,x,z);
		T.split(x,l-1,x,y);
		T.add(y,w);
		root=T.merge(T.merge(x,y),z);
		u=fa[t[u]];
	}
	if(d[u]>d[v])
	  swap(u,v);
	l=dfn[u],r=dfn[v];
	T.split(root,r,x,z);
	T.split(x,l-1,x,y);
	T.add(y,w);
	root=T.merge(T.merge(x,y),z);	
}
inline ll querySum(ll u,ll v){
	ll l,r,x,y,z,ans=0;
	while(t[u]!=t[v]){
		if(d[t[u]]<d[t[v]])
		  swap(u,v);
		l=dfn[t[u]],r=dfn[u];
		T.split(root,r,x,z);
		T.split(x,l-1,x,y);
		ans+=X[y].sum;
		root=T.merge(T.merge(x,y),z);
		u=fa[t[u]];
	}
	if(d[u]>d[v])
	  swap(u,v);
	l=dfn[u],r=dfn[v];
	T.split(root,r,x,z);
	T.split(x,l-1,x,y);
	ans+=X[y].sum;
	root=T.merge(T.merge(x,y),z);
	return ans;
}
inline ll queryMax(ll u,ll v){
	ll l,r,x,y,z,ans=0;
	while(t[u]!=t[v]){
		if(d[t[u]]<d[t[v]])
		  swap(u,v);
		l=dfn[t[u]],r=dfn[u];
		T.split(root,r,x,z);
		T.split(x,l-1,x,y);
		ans=max(ans,X[y].Max);
		root=T.merge(T.merge(x,y),z);
		u=fa[t[u]];
	}
	if(d[u]>d[v])
	  swap(u,v);
	l=dfn[u],r=dfn[v];
	T.split(root,r,x,z);
	T.split(x,l-1,x,y);
	ans=max(ans,X[y].Max);
	root=T.merge(T.merge(x,y),z);
	return ans;
}
inline ll queryMin(ll u,ll v){
	ll l,r,x,y,z,ans=INF;
	while(t[u]!=t[v]){
		if(d[t[u]]<d[t[v]])
		  swap(u,v);
		l=dfn[t[u]],r=dfn[u];
		T.split(root,r,x,z);
		T.split(x,l-1,x,y);
		ans=min(ans,X[y].Min);
		root=T.merge(T.merge(x,y),z);
		u=fa[t[u]];
	}
	if(d[u]>d[v])
	  swap(u,v);
	l=dfn[u],r=dfn[v];
	T.split(root,r,x,z);
	T.split(x,l-1,x,y);
	ans=min(ans,X[y].Min);
	root=T.merge(T.merge(x,y),z);
	return ans;
}
inline void reverse(ll u,ll v){
	ll x,y,z,h;
	top=root_=sum=0;
	if(d[u]>d[v])
	  swap(u,v);
	while(t[u]!=t[v]){
		S[++top]={dfn[t[v]],dfn[v]-dfn[t[v]]+1};
		v=fa[t[v]];
	}
	S[++top]={dfn[u],dfn[v]-dfn[u]+1};
	for(int i=top;i>=1;i--){
		T.split(root,S[i].begin+S[i].len-1-sum,x,z);
		T.split(x,S[i].begin-1-sum,x,y);
		root=T.merge(x,z);
		root_=T.merge(root_,y);
		sum+=S[i].len;
	}
	T.reverse(root_);
	for(int i=top;i>=1;i--){
		T.split(root,S[i].begin-1,x,z);
		T.split(root_,S[i].len,y,h);
		root=T.merge(T.merge(x,y),z);
		root_=h;
	}
}
int main(){
	n=read(),m=read(),rt=read();
	for(int u,v,i=1;i<n;i++){
		u=read(),v=read();
		add(u,v);
	}
	T.build(root,1,n,0);
	dfs1(rt,rt);
	dfs2(rt,rt);
	while(m--){
		scanf("%s",op+1);
		x=read(),y=read();
		if(op[3]=='c'){
			w=read();
			update(x,y,w);
		}
		else if(op[1]=='S'){
			write(querySum(x,y));
			putchar('\n');
		}
		else if(op[2]=='a'){
			write(queryMax(x,y));
			putchar('\n');
		}
		else if(op[2]=='i'){
			write(queryMin(x,y));
			putchar('\n');
		}
		else
		  reverse(x,y);
	}
	return 0;
}
```
