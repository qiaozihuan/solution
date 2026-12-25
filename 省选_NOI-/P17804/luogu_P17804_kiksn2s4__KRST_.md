**前置知识：可撤销并查集**\
这里不对该知识点进行细致讲解，可以自行搜索

## 思路

由题面易看出，本题考察知识为并查集

且由于带有参数 $k$，所以并查集需要支持查看历史版本或者撤销操作

而本题 $n$ 和 $m$ 达到 $10^6$，可持久化并查集会 TLE，所以正解是可撤销并查集

可以将所有操作视成一棵树，如果操作 $i$ 是由操作 $k$ 之后衍生的则连边 $i$->$j$\
显然 0（即初始状态：每个部落仅由一个家族构成）为根节点，则可以直接 dfs，在进入某节点时加入该节点操作，离开时删除

这样保证了每个操作仅加入删除各一次，时间复杂度约为 $O(m\log(n+m))$。（log 为并查集 `find` 函数复杂度）

### 具体实现：

对下文中以及代码中一些变量的定义：

$fa[]$：储存并查集的父指针\
（由于本题需要撤销操作，所以不能进行路径压缩。为保证时间复杂度，我们需要按秩合并或将小部落合并到大部落）

$siz[]$：部落大小

$now[]$：在当前并查集中代表该家族的节点（主要为操作 3 服务，具体看下文

$dead[]$：该家族是否被灭

$lz[]$：储存删除时需还原的位置、值等

#### 对于五个操作的加入

在每个操作前先判断 $a$、$b$ 是否被灭，若被灭则无需操作（4、5 则输出 `NO` 和 `0`）

**操作一**：

调用 `find` 查询 $now[a]$ 和 $now[b]$ 所在部落，将小部落合并到大部落

另外在 $lz[]$ 中存储该操作的 $opt$、$find(now[a])$、$find(now[b])$，后续删除操作中令小部落的 $fa$ 等于自身，大部落大小减去小部落大小即可

**操作二**：

将 $dead[a]$ 赋值为 1，$lz[]$ 存储 $a$ 方便还原

**操作三**

查询 $now[a]$ 所在部落，令该部落大小减 1

由于 $now[a]$ 在并查集中还连着很多子节点，不好操作，所以我们直接舍弃这个点，让这个点为空节点，并另开新的节点，令 $now[a]$ 等于新节点下表

再查询 $now[b]$ 所在部落，将 $now[a]$ 合并过去

$lz[]$ 储存原 $now[a]$、$a$、$now[a]$ 和 $now[b]$ 所在部落

**操作四、五**

简单查询即可，这里不过多阐述

## 代码

呃啊可能还有一些细节我讲的不太清楚吧，建议配套代码理解

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
struct quest{
	int op,k,a,b;
}q[1000005];
struct upd{
	int op,a,b,pos,pvnow;
}lz[1000005];
vector<int> r[1000005];
int fa[2000005],siz[2000005],now[1000005],dead[1000005];
int find(int x){
	return fa[x]==x?x:find(fa[x]);
}
int ans[1000006];
int gs;
void add(int i){
	int op=q[i].op;
	int a=q[i].a;
	int b=q[i].b;
	if(op==1){
		if(dead[a]||dead[b]) return;
		int qw=find(now[a]);
		int we=find(now[b]);
		if(qw==we) return;
		if(siz[qw]<siz[we]) swap(qw,we);
		siz[qw]+=siz[we];
		fa[we]=qw;
		lz[i].op=op,lz[i].a=qw,lz[i].b=we;
		return;
	}
	if(op==2){
		if(dead[a]) return;
		dead[a]=1;
		int qw=find(now[a]);
		siz[qw]--;
		lz[i].op=2;
		lz[i].a=qw;
		lz[i].b=a;
		return;
	}
	if(op==3){
		if(dead[a]||dead[b]) return;
		int qw=find(now[a]);
		int we=find(now[b]);
		lz[i].op=3;
		lz[i].pos=a;
		lz[i].pvnow=now[a];
		lz[i].a=qw;
		lz[i].b=we;
		siz[qw]--;
		now[a]=++gs;
		fa[gs]=we;
		siz[we]++;
		return;
	}
	if(op==4){
		if(dead[a]||dead[b]) return;
		int qw=find(now[a]);
		int we=find(now[b]);
		ans[i]=(qw==we);//cout<<(qw==we?"Yes":"No")<<"\n";
		return;
	}
	if(op==5){
		if(dead[a]) return;
		int qw=find(now[a]);
		ans[i]=siz[qw];//cout<<siz[qw]<<"\n";
		return;
	}
}
void del(int i){
	if(!lz[i].op) return;
	int a=lz[i].a;
	int b=lz[i].b;
	if(lz[i].op==1){
		siz[a]-=siz[b];
		fa[b]=b;
		return;
	}
	if(lz[i].op==2){
		dead[b]=0;
		siz[a]++;
		return;
	}
	int pos=lz[i].pos;
	int pvnow=lz[i].pvnow;
	if(lz[i].op==3){
		siz[a]++;
		siz[b]--;
		now[pos]=pvnow;
	}
}
void solve(int u){
	if(u) add(u);
	for(int i=0;i<r[u].size();i++) solve(r[u][i]);
	if(u) del(u);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	gs=n;
	for(int i=1;i<=m;i++){
		int op,k,a,b;
		cin>>op>>k>>a;
		if(op!=2&&op!=5) cin>>b;
		q[i]={op,k,a,b};
		r[k].push_back(i);
	}
	for(int i=1;i<=n;i++) fa[i]=i,siz[i]=1,now[i]=i;
	solve(0);
	for(int i=1;i<=m;i++) 
		if(q[i].op==4) cout<<(ans[i]?"Yes":"No")<<"\n";
		else if(q[i].op==5) cout<<ans[i]<<"\n";
	return 0;
}
```

如有错误欢迎指出
