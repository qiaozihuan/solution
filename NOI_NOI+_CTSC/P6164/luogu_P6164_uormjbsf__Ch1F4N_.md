来补最后一个后缀数据结构板子了。

由于题目中要求的是在后面插入，所以我写的实际上是一个前缀数据结构，下文中认为比较两个字符串的字典序时是**从后往前**比。

考虑将给定串所有前缀按照字典序大小插入一棵平衡树中。

考虑将前缀从小往大增量地插入平衡树中，考虑在插入前缀 $[1,i]$ 时如何比较其与前面前缀的字典序关系以将其插入平衡树。

对于前缀 $[1,i]$ 与前缀 $[1,j]$，考虑先比较 $S_i$ 与 $S_j$ 的大小关系，假若不同则可以直接得出结果，否则我们发现就需要比较前缀 $[1,i-1]$ 与前缀 $[1,j-1]$ 的字典序，由于这两个前缀均已经插入平衡树，所以假若可以 $O(1)$ 直到这两个前缀在平衡树上的 dfs 序大小关系就可以 $O(\log n)$ 插入一个前缀。

该如何维护 dfs 序的大小关系呢？

考虑对于平衡树上每个节点维护一个区间 $[l,r]$，像线段树那样，令左儿子区间为 $[l,mid]$，右儿子区间为 $[mid,r]$（这里区间和线段树稍有不同但是没关系），然后比较两个节点时就比较其对应区间的中点之间的大小关系，不难发现这与 dfs 序大小关系一致。

那该如何删除呢？

对于要删除的节点 $u$，假若其没有右儿子，那么直接把左儿子提上来，虽然这会使得上面父亲区间与儿子区间的对应关系被破坏，但是儿子真是的区间一定是理论上的区间的一个子区间，因此中点的性质依然保存。假若存在右儿子，那么就在左儿子子树中一直向右走直到没有右儿子，也就是走到左儿子子树中最大点，将最大点仿照前面的处理删除再传回来，用其代替掉真正要删除的节点即可。

查询出现次数考虑询问串 $T$ 是多少个前缀的后缀，我们发现如果是一个前缀的后缀话，那么将询问串开头加上一个字典序等于极小字符减去 $1$ 的字符与将询问串开头加上一个字典序等于极大字符加上 $1$ 的字符后，字典序大小关系发生了改变，否则不会改变，因此考虑用这两种方式分别查询下，再差分即可。

为了使得区间不掉精度，我们需要保证平衡树的树高，并且一般平衡树难以在合并分裂或者是旋转时维护区间的变化，因此考虑使用替罪羊树即可。

为了实现方便，代码中对读入的串做了些处理，具体可以见代码。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e6+114;
const long long inf = 2e18;
char S[maxn];
int len;
int q;
long long L[maxn],R[maxn];
int ls[maxn],rs[maxn],sz[maxn];
bool cmp(int x,int y){
    if(x==0) return true;
    if(y==0) return false;
    if(S[y]!=S[x]) return S[x]<S[y];
    else return (L[x-1]+R[x-1])>>1<=(L[y-1]+R[y-1])>>1;
}
int rt;
void pushup(int u){
	if(u==0) return ;
	sz[u]=sz[ls[u]]+sz[rs[u]]+1;
}
mt19937 rd(time(0));
vector<int> vec;
int delet;
void dfs(int u){
	if(u==0) return ;
	dfs(ls[u]);
	if(u!=delet) vec.push_back(u);
	dfs(rs[u]);
	ls[u]=rs[u]=sz[u]=L[u]=R[u]=0;
	return ;
}
int build(int l,int r,long long lt,long long rt){
	if(l>r) return 0;
	if(l==r){
		sz[vec[l]]=1;
		L[vec[l]]=lt,R[vec[l]]=rt;
		return vec[l];
	}
	int mid=(l+r)>>1;
	long long Mid=(lt+rt)>>1;
	ls[vec[mid]]=build(l,mid-1,lt,Mid);
	rs[vec[mid]]=build(mid+1,r,Mid,rt);
	pushup(vec[mid]);
	L[vec[mid]]=lt,R[vec[mid]]=rt;
	return vec[mid];
}
int rebuild(int u,long long lt,long long rt){
	vec.clear();
	dfs(u);
	return build(0,vec.size()-1,lt,rt);
}
const int B = 10;
const double warma = 0.75;
void maintain(int &cur){
	if(sz[cur]<B) return ;
	if(max(sz[ls[cur]],sz[rs[cur]])*warma<=min(sz[ls[cur]],sz[rs[cur]])) return ;
	cur=rebuild(cur,L[cur],R[cur]);
}
void ins(int &cur,int u,long long lt,long long rt){
	if(cur==0){
		cur=u;
		L[cur]=lt,R[cur]=rt;
		sz[cur]=1;
		return ;
	}
	lt=L[cur],rt=R[cur];
	long long mid=(lt+rt)>>1;
	if(cmp(u,cur)==true){
		ins(ls[cur],u,lt,mid);
	}
	else{
		ins(rs[cur],u,mid,rt);
	}
	maintain(cur);
	pushup(cur);
	return ;
}
int move(int &cur,int u,long long lt,long long rt){
	lt=L[cur],rt=R[cur];
	if(rs[cur]==0){
		int res=cur;
		cur=ls[cur];
		return res;
	}
	long long mid=(lt+rt)>>1;
	int res=move(rs[cur],u,mid,rt);
	maintain(cur);
	pushup(cur);
	return res;
}
void del(int &cur,int u,long long lt,long long rt){	
	lt=L[cur],rt=R[cur];
    if(cur==u){
		if(ls[cur]==0){
			cur=rs[cur];
			L[u]=R[u]=sz[u]=ls[u]=rs[u]=0;			
		}else{
			long long mid=(lt+rt)>>1;
			int res=move(ls[cur],u,lt,mid);	
			swap(L[res],L[cur]);
			swap(R[res],R[cur]);
			swap(sz[res],sz[cur]);
			swap(ls[res],ls[cur]);
			swap(rs[res],rs[cur]);
			int cle=cur;
			cur=res;
			L[cle]=R[cle]=sz[cle]=ls[cle]=rs[cle]=0;
		}
		pushup(cur);
        return ;
    }
	long long mid=(lt+rt)>>1;
	if(cmp(u,cur)==true){
		del(ls[cur],u,lt,mid);
	}
	else{
		del(rs[cur],u,mid,rt);
	}
	maintain(cur);
	pushup(cur);
	return ;
}
int ask(int cur,string L){
	if(cur==0) return 0;
	bool flag=false;
	for(int j=cur,i=L.size()-1;;i--,j--){
		if(S[j]<L[i]){
			flag=true;
			break;
		}
		if(S[j]>L[i]){
			flag=false;
			break;
		}
	}
	if(flag==true){
		return 1+sz[ls[cur]]+ask(rs[cur],L);
	}else{
		return ask(ls[cur],L);
	}
}
int lst;
void f(string &s,int mask){
	for(int i=0;i<(int)s.size();i++)
		mask=(mask*131+i)%(int)s.size(),swap(s[i],s[mask]);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>q;
	string init;
	cin>>init;
	len=init.size();
	len++;
	S[1]='A'-1;
	for(int i=2;i<=len;i++) S[i]=init[i-2];
	for(int i=1;i<=len;i++) ins(rt,i,0,inf);
	while(q--){
		string opt,str;
		int ct;
		cin>>opt;
		if(opt=="ADD"||opt=="QUERY") cin>>str,f(str,lst);
		else cin>>ct;
		if(opt=="ADD"){
			for(char x:str){
				S[++len]=x;
				ins(rt,len,0,inf);
			}
		}else if(opt=="DEL"){
			for(int i=1;i<=ct;i++){
				del(rt,len,0,inf);
				len--;
			}
		}else{
			int ans=0;
			cout<<(ans=(ask(rt,(char)('Z'+1)+str)-ask(rt,(char)('A'-2)+str)))<<'\n';
			lst^=ans;
		}
	}
	return 0;
}
```
