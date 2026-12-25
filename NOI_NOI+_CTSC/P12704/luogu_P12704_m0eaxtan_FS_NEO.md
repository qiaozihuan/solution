FS 喜欢主席树合并。

***

主席树合并，具体就是每个节点建一棵主席树，表示其可达点，这种做法在一般 DAG 上并没有复杂度保证。但是 DAG 可达性的题要么是特殊图，要么只能 bitset。前者本就构造特殊，很难再去卡。

主席树合并最大的缺点是空间复杂度大，因为合并时每遍历到一个点就要开新点，时空复杂度接近同级，需要卡空间。对于本题，对线段树节点的结构体使用位分离即可通过。注意存图应使用链式前向星节约空间。

```cpp
/*

		2025.7.9

  * Happy Zenith Noises *

*/
#include<bits/stdc++.h>
#define pb push_back
#define fi first
#define se second
using namespace std;
typedef pair<int,int>P;
const int MAXN=1505,MAXN2=500005,mod=1e9+7;
int n,m,T,seed;
int cnt,dfn[MAXN*MAXN],low[MAXN*MAXN],c[MAXN*MAXN];
int ord[MAXN*MAXN],cnto,tot,cntt;
bool ins[MAXN*MAXN];
struct fs{
	int cnt1,head[MAXN*MAXN],ver[3*MAXN*MAXN],nxt[3*MAXN*MAXN];
	void init(){
		cnt1=0;
		memset(head,0,sizeof(head));
		memset(ver,0,sizeof(ver));
		memset(nxt,0,sizeof(nxt));
	}
	void add(int x,int y){cnt1++;ver[cnt1]=y,nxt[cnt1]=head[x],head[x]=cnt1;}
}g,gg;
vector<P>tg;
stack<int>st;
int gt(int x,int y){return (x-1)*m+y;}
bool ch(int x,int y){return x>=1&&x<=n&&y>=1&&y<=m;}
mt19937_64 R;string t;
inline void init(int seed){R=mt19937_64(seed);}
inline int get(int l,int r){
    uniform_int_distribution<int> distribution(l,r);
    return distribution(R);
}
void tarjan(int x){
	ins[x]=1;st.push(x);
	cnt++;dfn[x]=low[x]=cnt;
	for(int ii=g.head[x];ii;ii=g.nxt[ii]){
		int i=g.ver[ii];
		if(!dfn[i]){
			tarjan(i);
			low[x]=min(low[x],low[i]);
		}
		else if(ins[i])low[x]=min(low[x],dfn[i]);
	}
	if(low[x]==dfn[x]){
		tot++;int t;
		do{
			t=st.top();st.pop();ins[t]=0;
			c[t]=tot;
		}while(t!=x);
	}
}
struct node{
	unsigned int l:26;
	unsigned int r:26;
	unsigned int val:1;
}tree[MAXN*MAXN*30];
int neo(int x){
	cntt++;
	tree[cntt]=tree[x];
	return cntt;
} 
int add(int x,int l,int r,int t){
	x=neo(x);
	if(l==r){
		tree[x].val=1;
		return x;
	}
	int mid=(l+r)>>1;
	if(t<=mid)tree[x].l=add(tree[x].l,l,mid,t);
	else tree[x].r=add(tree[x].r,mid+1,r,t);
	return x;
}
int merge(int x,int y,int l,int r){
	if(x==y)return x;
	if(!x||!y)return x+y;
	x=neo(x);
	if(l==r){
		tree[x].val|=tree[y].val;
		return x;
	}
	int mid=(l+r)>>1;
	tree[x].l=merge(tree[x].l,tree[y].l,l,mid);
	tree[x].r=merge(tree[x].r,tree[y].r,mid+1,r);
	return x;
}
bool ask(int x,int l,int r,int t){
	if(!x)return 0;
	if(l==r)return (tree[x].val?1:0);
	int mid=(l+r)>>1;
	if(t<=mid)return ask(tree[x].l,l,mid,t);
	return ask(tree[x].r,mid+1,r,t);
}
void clear2(){vector<P>().swap(tg);}
signed main(){
	int A,B,X,Y;
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>m>>T>>seed;init(seed);
    for(int i=1;i<=n;i++){
    	cin>>t;
    	for(int j=1;j<=m;j++){
    		if(t[j-1]=='U'){
    			if(ch(i,j+1))g.add(gt(i,j),gt(i,j+1));
    			if(ch(i,j-1))g.add(gt(i,j),gt(i,j-1));
    			if(ch(i+1,j))g.add(gt(i,j),gt(i+1,j));
			}
    		else if(t[j-1]=='R'){
    			if(ch(i,j-1))g.add(gt(i,j),gt(i,j-1));
    			if(ch(i+1,j))g.add(gt(i,j),gt(i+1,j));
    			if(ch(i-1,j))g.add(gt(i,j),gt(i-1,j));
			}
    		else if(t[j-1]=='D'){
    			if(ch(i,j+1))g.add(gt(i,j),gt(i,j+1));
    			if(ch(i,j-1))g.add(gt(i,j),gt(i,j-1));
    			if(ch(i-1,j))g.add(gt(i,j),gt(i-1,j));
			}
    		else{
    			if(ch(i,j+1))g.add(gt(i,j),gt(i,j+1));
    			if(ch(i+1,j))g.add(gt(i,j),gt(i+1,j));
    			if(ch(i-1,j))g.add(gt(i,j),gt(i-1,j));
			}
		}
	}
	for(int i=1;i<=gt(n,m);i++)if(!dfn[i])tarjan(i);
	memset(dfn,0,sizeof(dfn));memset(low,0,sizeof(low));
	for(int i=1;i<=gt(n,m);i++){
		for(int jj=g.head[i];jj;jj=g.nxt[jj]){
			int j=g.ver[jj];
			int x=c[i],y=c[j];
			if(x!=y)tg.pb({x,y});
		}
	}
	sort(tg.begin(),tg.end());
	tg.erase(unique(tg.begin(),tg.end()),tg.end());
	g.init();
	for(P i:tg)gg.add(i.fi,i.se),g.add(i.se,i.fi),low[i.fi]++;
	queue<int>q;while(!q.empty())q.pop();
	for(int i=1;i<=tot;i++)if(!low[i])q.push(i);
	while(!q.empty()){
		int x=q.front();q.pop();ord[++cnto]=x;
		for(int ii=g.head[x];ii;ii=g.nxt[ii]){
			int i=g.ver[ii];
			low[i]--;
			if(!low[i])q.push(i);
		}
	}
	clear2();
	for(int i=1;i<=tot;i++){
		int x=ord[i];
		dfn[x]=neo(0);
		dfn[x]=add(dfn[x],1,tot,x);
		for(int jj=gg.head[x];jj;jj=gg.nxt[jj]){
			int j=gg.ver[jj];
			dfn[x]=merge(dfn[x],dfn[j],1,tot);
		}
	}
	while(T--){
		A=get(1,n),B=get(1,m),X=get(1,n),Y=get(1,m);
		cout<<ask(dfn[c[gt(A,B)]],1,tot,c[gt(X,Y)]);
	}
    return 0;
}
```
