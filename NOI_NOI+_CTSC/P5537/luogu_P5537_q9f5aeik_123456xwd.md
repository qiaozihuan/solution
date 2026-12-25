我们考虑一下，他的树的形态是不变的，那么我们可以考虑一下给每个点维护一个序列，表示从根按照题目要求走到这个点的序列（这个序列是唯一的），**然后通过差分就知道从一个点到另一个点的序列**。

那么，对于单个询问，我们就是要找到一个最大的 $res\in[l,r]$，使得根节点到 $x$ 的序列加上 $a_{l,res}$ 在原来的树上出现过。

那么我们就可以考虑用 hash 来维护一下根节点到每个点的序列，由于 hash 满足可加性，我们可以

用一个线段树来维护一下 $a$ 序列的 hash 值，然后在上面线段树二分即可。

具体来说，假设当前我们到了被 $l,r$ 包含的一层，他前面的 hash 值我们已经知道了。

若前面的 hash 值加上其左子树的 hash 值出现过，那么加上后向右递归。

否则向左递归即可。

需要特判一下一个点都走不了的情况。

至于修改，线段树单点修改即可。

并且需要注意的是，由于这里的 hash 值会很大，我们需要对于根节点到每个点的 hash 值搞一个 hash 表。

具体来说，我们对根到每个节点的路径搞一个双 hash，然后我们给这两个 hash 值搞一搞，然后拉链法防止冲突即可。

注意卡常！

```c++
#include<utility>
#include<algorithm>
#include<cmath>
#include<cstdio>
#include<vector>
#define p_b push_back
#define m_p make_pair
#define ls k<<1
#define rs k<<1|1
#define mid ((l+r)>>1)
#define pii pair<unsigned long long,unsigned long long>

static char buf[1000000],*p1=buf,*p2=buf,obuf[1000000],*p3=obuf;
#define getchar() p1==p2&&(p2=(p1=buf)+fread(buf,1,1000000,stdin),p1==p2)?EOF:*p1++
template<typename dy> dy abs(dy x){return x>0?x:-x;}
template<typename dy> dy max(dy x,dy y){return x>y?x:y;}
template<typename dy> dy min(dy x,dy y){return x<y?x:y;}
template<typename dy> void swap(dy &x,dy &y){x^=y;y^=x;x^=y;}
template<typename dy>
void read(dy &x){
	x=0;int f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9')x=x*10+c-'0',c=getchar();
	x*=f;
}
template<typename dy>
void write(dy x){
	if(x<0){putchar('-');x=-x;}
	if(x>9) write(x/10);
	putchar(x%10+48);
}
void write(char x){putchar(x);}
void read(char t[]){
	char *s=t;
	while((*s=getchar())==' '||*s=='\n');
	while((*++s=getchar())!=' '&&*s!='\n'&&*s!=EOF);
	*s=0;
}
template<typename dy,typename... Args> void read(dy &x,Args &...args){read(x);read(args...);}
template<typename dy,typename... Args> void write(dy x,Args ...args){write(x);write(args...);}

using namespace std;

const int N=5e5+5;
const unsigned long long base=2e6-17,Mod=1999979;

const pii p=m_p(71,853);
inline pii operator + (const pii &a,const pii &b){
	return m_p(a.first+b.first,a.second+b.second);
}
inline pii operator * (const pii &a,const pii &b){
	return m_p(a.first*b.first,a.second*b.second);
}
inline bool operator == (const pii &a,const pii &b){
	return (a.first==b.first&&a.second==b.second);
}
pii pn[N];
inline void init(){
	pn[0]=m_p(1,1);
	for(int i=1;i<N;i++) pn[i]=pn[i-1]*p;
}
struct node{
	int nt,id;
	pii x;
}a[N];
int head[N<<2],at;
inline void insert(pii x,int tmp){
	int key=(x.first*base%Mod+x.second)%Mod;
	a[++at].nt=head[key],head[key]=at,a[at].x=x,a[at].id=tmp;
}
inline int find(pii x){
	int key=(int)((1ll*x.first*base%Mod+x.second)%Mod);
	for(int i=head[key];i;i=a[i].nt){
		if(a[i].x==x)return a[i].id;	
	}
	return 0;
}
int n,m,q;
int rt,w[N];
vector<int> G[N];
pii Hash[N];
void dfs(int u){
	sort(G[u].begin(),G[u].end());//按照大小排序
	int cnt=0;
	for(auto v : G[u]){
		cnt++;
		Hash[v]=Hash[u]*p+m_p(cnt,cnt);
		dfs(v);
	}
}
pii tree[N<<2];
inline void push_up(int k,int l,int r){
	tree[k]=tree[ls]*pn[r-mid]+tree[rs];
}
void build(int k,int l,int r){
	if(l==r){
		tree[k]=m_p(w[l],w[l]);
		return;
	}
	build(ls,l,mid);build(rs,mid+1,r);
	push_up(k,l,r);
}
void change(int k,int l,int r,int pos,int val){
	if(l==r){
		tree[k]=m_p(val,val);
		return;
	}
	if(pos<=mid) change(ls,l,mid,pos,val);
	else change(rs,mid+1,r,pos,val);
	push_up(k,l,r);
}
int query(int k,int l,int r,int x,int y,pii &res){
	if(l>r) return 0;
	if(l==r){
		res=res*p+tree[k];
		return find(res);
	}
	int ans=0;
	if(x<=l&&r<=y){
		ans=find(res*pn[mid-l+1]+tree[ls]);
		if(!ans) return query(ls,l,mid,x,y,res);
		res=res*pn[mid-l+1]+tree[ls];
		int tmp=query(rs,mid+1,r,x,y,res);
		return (tmp==0?ans:tmp);
	}
	if(y<=mid) return query(ls,l,mid,x,y,res);
	if(x>mid) return query(rs,mid+1,r,x,y,res);
	int tx=0,ty=0;
	if(x<=mid) tx=query(ls,l,mid,x,y,res);
	if(y>mid) ty=query(rs,mid+1,r,x,y,res);
	return (ty==0?tx:ty);
}
signed main(){
	init();
	read(n,m,q);
	for(int fa,i=1;i<=n;i++){
		read(fa);
		if(!fa) rt=i;
		else G[fa].p_b(i);
	}
	for(int i=1;i<=m;i++) read(w[i]);
	Hash[rt]=m_p(0,0);
	dfs(rt);
	for(int i=1;i<=n;i++) insert(Hash[i],i);
	build(1,1,m);
	int opt,x,l,r,t,k,ans;
	while(q--){
		read(opt);
		if(opt==1){
			read(x,l,r);
			pii res=Hash[x];
			ans=query(1,1,m,l,r,res);
			if(!ans) ans=x;
			write(ans,'\n');
		}
		else{
			read(t,k);
			change(1,1,m,t,k);
		}
	}
	return 0;	
}
```
