模拟赛被这题创飞了，超级大分讨 /kel

首先是 $K > 2$ 的情况和 $K=2$ 的情况是一样的，因为两个机器人的相对位置一定不会改变，因此只需要看最左和最右的两个机器人就行了。

如果把取 max 操作和取 min 操作看成边，那么图中可能会在两个数之前存在 $\leftarrow$ 和 $\rightarrow$ 的单向边，也有可能不存在任何边。

值得注意的是，一个联通分量中的数要么单调增，要么单调减。

先判断这两个机器人能到的区间是否有交，没有一定不合法。

然后看这两个机器人之间的单向边的情况，如果只有 $\leftarrow$ 或 $\rightarrow$ 就一定合法。

这两个机器人能到的区间一定有交，所以中间的单向边分布情况一定是若干个 $\rightarrow$ 连接若干个 $\leftarrow$。

如果在取 max 或 min 时，两个机器人能同时向中间走（即始终反向），那么这也是合法的。

如果不能同时向中间走（即始终正向），若左机器人的左边第一个单向边是 $\rightarrow$，那么可以先整体向左走，因为左机器人有一个 $\rightarrow$ 可以一直顶到它，所以右机器人可以无限向左走，这是合法的。同理若右机器人的右边第一个单向边是 $\leftarrow$，也是合法的。

做到这就结束了？想多了。

在同时向右走的过程中，如果右机器人跨过 $\rightarrow$ 之前，左机器人就已经跨过第一个 $\rightarrow$ 了，此时依然合法，因为可以一直左走顶左机器人。向左走的过程和这种是类似的。

复杂度利用大量前缀和可以做到线性，但我写的就很随便了。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int n,m,a[N];
int id=0,L[N],R[N],X[N],Y[N],pos[N],op[N];
int pre[N],bac[N];
int sl[N],sr[N];
struct node{
	int l,r; 
	node(int L,int R=-1){
		l=L,r=R;
	}
	bool operator<(const node&other)const{
		return l<other.l;
	}
};
set<node> s;
void assgin(int l,int r){
	auto itr=s.lower_bound(node(r,r));
	auto itl=s.lower_bound(node(l,l));
	if((itl->l)!=l) itl--;
	int x=itl->l,y=itr->r;
	itr++;
	s.erase(itl,itr);
	s.insert(node(x,y));
}
int edge(int x,int y){
	if(x<y && x==1) return 1;
	if(x>y && x==n) return 1;
	if(x<y && ((a[y]>a[x]&&a[y]>a[x-1])||(a[y]<a[x]&&a[y]<a[x-1]))) return 1;
	if(x>y && ((a[y]>a[x]&&a[y]>a[x+1])||(a[y]<a[x]&&a[y]<a[x+1]))) return 1;
	return 0;
}
int delt(int x){
	if(a[x+1]>a[x] && a[x+1]>a[x-1]) return 1;
	if(a[x-1]>a[x] && a[x-1]>a[x+1]) return -1;
	return 0;
}
bool exists_program(std::vector<int> x){
	int k=x.size(),y;
	int cl=1,cr=id;
	vector<int> v=x;
	for(int i=1;i<=k;++i){
		v[i-1]++;
		y=v[i-1];
		cl=max(cl,X[pos[y]]);
		cr=min(cr,Y[pos[y]]);
	}
	if(cl>cr) return false; 
	cl=pos[v[0]];
	cr=pos[v[k-1]];
	if(sl[cr-1]-sl[cl-1]==0||sr[cr-1]-sr[cl-1]==0) return true;
	if(pre[v[0]]!=-1 || bac[v[k-1]]!=1 ) return true;
	if(delt(v[0])+delt(v[k-1])==0) return true;
	if(R[cl]-v[0]<R[cr]-v[k-1]||v[0]-L[cl]>v[k-1]-L[cr]) return true;
	return false;
}
void sol(){
	s.clear();
	for(int i=1;i<=n;++i) s.insert(node(i,i));
	for(int i=1;i<n;++i){
		int tmp=0;
		if(edge(i,i+1)) tmp++;
		if(edge(i+1,i)) tmp++;
		if(tmp==2) assgin(i,i+1);
	}
	for(auto it=s.begin();it!=s.end();++it){
		++id;
		L[id]=it->l,R[id]=it->r;
	}
	op[0]=1;
	for(int i=1;i<=id;++i){
		for(int j=L[i];j<=R[i];++j) pos[j]=i;
		sl[i]=sl[i-1];
		sr[i]=sr[i-1];
		if(i<id){
			if(edge(R[i],R[i]+1)) op[i]=1,sr[i]++; //->
			else if(edge(R[i]+1,R[i])) op[i]=-1,sl[i]++; //<-
			else op[i]=0;
		}
	}
	op[id]=-1;
	for(int i=1;i<=id;++i)
		for(int j=L[i];j<=R[i];++j)
			pre[j]=op[i-1];
	for(int i=id;i>=1;i--)
		for(int j=L[i];j<=R[i];++j)
			bac[j]=op[i];
	X[1]=1;
	for(int i=2;i<=id;++i){
		if(op[i-1]>=0) X[i]=i;
		else X[i]=X[i-1];
	}
	Y[id]=id;
	for(int i=id-1;i>=1;i--){
		if(op[i]<=0) Y[i]=i;
		else Y[i]=Y[i+1];
	}
}
void initialize(std::vector<int> p){
	n=p.size();
	for(int i=1;i<=n;++i) a[i]=p[i-1];
	sol();
}
```
