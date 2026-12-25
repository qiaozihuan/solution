首先容易想到这道题能用 AC 自动机做，现在最高赞题解就是用的 AC 自动机。建出 $\mathrm{fail}$ 树后的操作可以参考已有题解，我就不多赘述了。但是现在的所有 AC 自动机题解构建 $\mathrm{fail}$ 指针都是暴力跳的，虽然很难卡，但是复杂度是假的。

这里提供一种 $O(N\log |\Sigma|)$ 的 AC 自动机建法，其中 $N$ 是字符串总长度，$\Sigma$ 是字符集。

众所周知，无论你是用通常写法每次把不存在的 $son_{u,c}$ 指向 $son_{fail_u,c}$，还是暴力跳 $\mathrm{fail}$ 并且记忆化，构建 AC 自动机 $\mathrm{fail}$ 指针的复杂度都是 $N|\Sigma|$。

怎么办呢，考虑通常写法中，对于一个 $u$，它的 $son_{u,c}$ 由两部分构成，一部分是 Trie 树上的儿子，另一部分是从 $fail_u$ 继承过来的儿子。

容易想到这个可以用一个类似于**可持久化线段树**和**线段树合并**生的孩子的东西来维护。

具体来说，最初在 Trie 中插入字符串的时候，用一棵动态开点线段树代替数组来维护每个结点的儿子。然后在初始化 AC 自动机的时候，将 $u$ 对应的线段树和 $fail_u$ 进行一个类似于线段树合并的操作。

具体来说，从初始化 AC 自动机的通常写法开始考虑。

```cpp
//这是我平时用的板子
void Build(){
	queue<int> q;
	forup(i,0,25){
		if(son[0][i]) q.push(son[0][i]);
	}
	while(q.size()){
		int u=q.front();q.pop();
		forup(i,0,25){
			if(son[u][i]){
				fail[son[u][i]]=son[fail[u]][i];//1
				q.push(son[u][i]);
			}else{
				son[u][i]=son[fail[u]][i];//2
			}
		}
	}
}
```

递归时，若线段树上 $u$ 的一个结点没有左儿子，那么这整个儿子都要进行上面代码中的操作 $2$，可以直接继承 $fail_u$ 对应结点的左儿子。

![](https://cdn.luogu.com.cn/upload/image_hosting/jmq3ows4.png)

比如像这样，假如 Trie 上 $u$ 只有这三个儿子，那么剩余儿子都能直接连向 $fail_u$ 的对应子树。

对于 $u$ 上已有的叶子结点，要进行上面代码中的操作 $1$，这个在叶子结点操作即可。

然后剩余操作都和 AC 自动机一样了，那么分析一下上面操作的复杂度。

容易发现，每插入一个字符串 $t$，会新建 $O(|t|\log |\Sigma|)$ 个结点，那么结点总数就是 $O(N\log |\Sigma|)$ 的。而线段树合并时，每个结点只会访问一次，故时间空间复杂度均是 $O(N\log|\Sigma|)$。

然后建出 $\mathrm{fail}$ 树后，每次插入一个文本串的复杂度是 $O(n\log |\Sigma|)$，其中 $n$ 是文本串的长度。带 $\log$ 是因为每次找下一个状态需要在线段树上查询叶子。显然这个 $\log$ 和每个结点维护单点加/单点求值是加算关系，所以数据结构维护树上信息的时间复杂度仍然是 $O(N\log N)$，不会变成双 $\log$，实测总共只跑了 350ms 左右（但是跑不过 $O(N\sqrt{N})$ 小常数做法 o(╥﹏╥)o）。

## 完整代码

```cpp
#include<bits/stdc++.h>
#define mem(a,b) memset(a,b,sizeof(a))
#define forup(i,s,e) for(int i=(s);i<=(e);i++)
#define fordown(i,s,e) for(int i=(s);i>=(e);i--)
#ifdef DEBUG
#define msg(args...) fprintf(stderr,args)
#else
#define msg(...) void()
#endif
using namespace std;
#define gc getchar()
inline int read(){
    int x=0,f=1;char c;
    while(!isdigit(c=gc)) if(c=='-') f=-1;
    while(isdigit(c)){x=(x<<3)+(x<<1)+(c^48);c=gc;}
    return x*f;
}
#undef gc
const int N=1e5+5,M=1e4;
int n,m;
vector<int> name[2][50005];//很蠢的写法，分别存姓和名
vector<int> pth[50005];//每个文本串对应路径，总点数是 O(N) 的
int str[N];
int Ed[N];//每个模式串的结束状态
vector<int> e[N];
int st[N],ed[N],Tm;//子树内 dfn 序开头和结尾
int ST[20][N];
void dfs(int x,int fa){
	st[x]=++Tm;
	ST[0][Tm]=st[fa];
	for(auto i:e[x]){
		dfs(i,x);
	}
	ed[x]=Tm;
}
void initlca(){
	forup(i,0,18){
		forup(j,1,Tm-(1<<(i+1))+1){
			ST[i+1][j]=min(ST[i][j],ST[i][j+(1<<i)]);
		}
	}
}
int lca(int u,int v){//O(nlogn)-O(1) lca，主要是懒得写倍增
	if(u==v) return st[u];
	u=st[u],v=st[v];
	if(u>v) swap(u,v);
	++u;
	int len=31^__builtin_clz(v-u+1);
	return min(ST[len][u],ST[len][v-(1<<len)+1]);
}
struct BIT{//树状数组
	int c[N];
	void upd(int x,int k){for(;x<=Tm;x+=x&-x)c[x]+=k;}
	int sum(int x){int res=0;for(;x>0;x-=x&-x)res+=c[x];return res;}
	int query(int x){return sum(ed[x])-sum(st[x]-1);}
}mt;
struct AC_Automaton_with_SegTree{
	#define mid ((l+r)>>1)
	#define lson l,mid,ls[id]
	#define rson mid+1,r,rs[id]
	int ls[N*20],rs[N*20],num[N*20],cntt;//num 只在叶子结点有用，是这个指针所指向的 Trie 上的结点
	void Update(int P,int X,int l,int r,int &id){//插入一个儿子
		if(!id) id=++cntt;
		if(l==r){
			num[id]=X;
			return;
		}
		if(P<=mid) Update(P,X,lson);
		else       Update(P,X,rson);
	}
	int Ask(int P,int l,int r,int id){//询问指针 P 指向的 Trie 上的结点
		if(!id) return 0;
		if(l==r){
			return num[id];
		}
		if(P<=mid) return Ask(P,lson);
		else       return Ask(P,rson);
	}
	int root[N],fail[N],cntn;//root 是 Trie 上结点对应线段树的根
	int Insert(int len){//插入字符串
		int p=0;
		forup(i,1,len){
			int c=str[i];
			if(!Ask(c,0,M,root[p])) Update(c,++cntn,0,M,root[p]);
			p=Ask(c,0,M,root[p]);
		}
		return p;
	}
	queue<int> q;
	void Merge(int l,int r,int u,int &v){//将 v 合并到 u 上
		if(!v){v=u;return;}//如果没有这个儿子，就执行上文操作 2
		if(l==r){//到了叶子，执行操作 1
			fail[num[v]]=num[u];
			q.push(num[v]);
			return;
		}
		Merge(l,mid,ls[u],ls[v]);
		Merge(mid+1,r,rs[u],rs[v]);
	}
	void Build(){
		Merge(0,M,0,root[0]);//注意对于不存在的指针默认指向 0，线段树合并时通常也有类似的预定义
		while(q.size()){
			int u=q.front();q.pop();
			e[fail[u]].push_back(u);//这个加边是为了树上操作做的
			Merge(0,M,root[fail[u]],root[u]);
		}
	}
	void work1(){//求出每个文本串占用的所有状态，并且顺带解决问题 1 的单点加
		forup(q,1,n){
			vector<int> &vec=pth[q];
			forup(p,0,1){
				int u=0;
				vec.push_back(u);
				mt.upd(st[u],1);
				for(auto i:name[p][q]){
					u=Ask(i,0,M,root[u]);
					vec.push_back(u);
					mt.upd(st[u],1);
				}
			}
			sort(vec.begin(),vec.end(),[&](int a,int b){
				return st[a]<st[b];
			});
			int sz=vec.size();
			forup(i,0,sz-2){
				mt.upd(lca(vec[i],vec[i+1]),-1);
			}
		}
	}
	int work2(int q){//问题 2 的单点求和
		int res=0;
		vector<int> &vec=pth[q];
		for(auto u:vec){
			res+=mt.sum(st[u]);
		}
		int sz=vec.size();
		forup(i,0,sz-2){
			res-=mt.sum(lca(vec[i],vec[i+1]));
		}
		return res;
	}
}mac;
signed main(){
	n=read();m=read();
	forup(i,1,n){
		int l=read();
		forup(j,1,l){
			int a=read();
			name[0][i].push_back(a);
		}
		l=read();
		forup(j,1,l){
			int a=read();
			name[1][i].push_back(a);
		}
	}
	forup(i,1,m){
		int l=read();
		forup(j,1,l){
			str[j]=read();
		}
		Ed[i]=mac.Insert(l);
	}
	mac.Build();
	dfs(0,0);
	initlca();
	mac.work1();
	forup(i,1,m){
		printf("%d\n",mt.query(Ed[i]));
	}
	mem(mt.c,0);
	forup(i,1,m){
		mt.upd(st[Ed[i]],1);mt.upd(ed[Ed[i]]+1,-1);
	}
	forup(i,1,n){
		printf("%d ",mac.work2(i));
	}
}
```
