**AC 自动机+虚树+主席树神仙综合题**

## 1.分析：

首先，查询第 $k$ 大是困难的，我们想到二分答案第 $k$ 大的值，将问题转化为每次判定 $cnt_i\times v_i \gt mid$ 的个数与 $k$ 的关系。

根据题意，容易想到对 $n$ 个模式串建好 AC 自动机，对每个主串匹配。根据 $fail$ 树的性质容易得到每个模式串在该主串出现的次数就是这个模式串的结尾字符的子树内匹配到过的节点总次数。匹配到每一个点就把该点 $cnt$ 加 $1$，最后暴力统计每个模式串结尾字符的子树信息即可。

~~当然这样还是太暴力了。~~

我们发现，每次主串匹配时匹配到的节点个数是有限的，因为 $\sum |S| \le 5\times 10^5$，因此考虑建虚树。

并且由于不在虚树上的节点一定没有匹配到过（在虚树上的节点也可能没有匹配到过），所以虚树上任意一条父亲与孩子的树边中省略的点的 $cnt$ 一定与孩子的 $cnt$ 相同。

现在，对于每条虚树上的边，其对应 $fail$ 树上的节点的 $cnt$ 都相同，我们继续改式子，将求 $cnt_i\times vi \gt mid$ 的个数改为求 $vi \gt \lceil \frac{mid}{cnt_i} \rceil$ 的个数。由于虚树的点个数有限，只要能对每条边快速求出这个值就可以了。

显然对 $v_i$ 的值域建主席树维护，修改和查询操作都是正常的，不再赘述。

## 2.代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1000005;
int n,m,ch[N][4],trie_idx,fail[N];
int rt[N],idx,dfn[N],node_cnt,fa[N][20],dep[N],a[N],flag[N];
int sz[N],sz2[N];
vector<int> v[N],g[N],g2[N];
queue<int> q;
char str[N];
struct seg{
	int lc,rc,sum;
}tr[N<<5];
bool cmp(int x,int y){
	return dfn[x]<dfn[y];
}
int update(int x,int l,int r,int w){
	int xx=++node_cnt;
	tr[xx]=tr[x];
	tr[xx].sum++;
	if(l==r) return xx;
	int mid=l+r>>1;
	if(mid>=w) tr[xx].lc=update(tr[xx].lc,l,mid,w);
	else tr[xx].rc=update(tr[xx].rc,mid+1,r,w);
	return xx;
}
int query(int x1,int x2,int l,int r,int L,int R){
	if(l>=L&&r<=R) return tr[x1].sum-tr[x2].sum;
	int mid=l+r>>1,cnt=0;
	if(mid>=L) cnt+=query(tr[x1].lc,tr[x2].lc,l,mid,L,R);
	if(mid<R) cnt+=query(tr[x1].rc,tr[x2].rc,mid+1,r,L,R);
	return cnt;
}
void insert(char *s,int x){
	int nw=0,len=strlen(s+1);
	for(int i=1;i<=len;i++){
		if(!ch[nw][s[i]-'a']) ch[nw][s[i]-'a']=++trie_idx;
		nw=ch[nw][s[i]-'a'];
	}
	v[nw].push_back(x);
}
void get_fail(){
	for(int i=0;i<4;i++){
		if(ch[0][i]){
			q.push(ch[0][i]);
		}
	}
	while(!q.empty()){
		int x=q.front();
		q.pop();
		for(int i=0;i<4;i++){
			if(ch[x][i]){
				fail[ch[x][i]]=ch[fail[x]][i];
				q.push(ch[x][i]);
			}
			else{
				ch[x][i]=ch[fail[x]][i];
			}
		}
	}
	for(int i=1;i<=trie_idx;i++){
		g[fail[i]].push_back(i);
	}
}
void dfs_fail(int x,int fth){
	fa[x][0]=fth;
	dep[x]=dep[fth]+1;
	for(int i=1;i<20;i++){
		fa[x][i]=fa[fa[x][i-1]][i-1];
	}
	rt[x]=rt[fail[x]];
	dfn[x]=++idx;
	for(int y:v[x]){
		rt[x]=update(rt[x],1,1000,y);
	}
	for(int y:g[x]){
		dfs_fail(y,x);
	}
}
int lca(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	for(int i=19;i>=0;i--){
		if(dep[fa[x][i]]>=dep[y]){
			x=fa[x][i];
		}
	}
	if(x==y) return x;
	for(int i=19;i>=0;i--){
		if(fa[x][i]!=fa[y][i]){
			x=fa[x][i],y=fa[y][i];
		}
	}
	return fa[x][0];
}
int dfs(int x,int fth,int mid){
	int cnt=0;
	sz2[x]=sz[x];//这里需要新开一个sz2数组，因为sz数组会重复使用多次，不能修改
	for(int y:g2[x]){
		cnt+=dfs(y,x,mid);
		sz2[x]+=sz2[y];
	}
	if(x){
		int xx=(mid+sz2[x]-1)/sz2[x];//上取整
		if(xx<=1000) cnt+=query(rt[x],rt[fth],1,1000,xx,1000);
  //判断xx<=1000也是小优化
	}
	return cnt;
}
bool check(int mid,int k){
	return dfs(0,0,mid)>=k;
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		int x;
		scanf("%s%d",str+1,&x);
		insert(str,x);
	}
	get_fail();//建AC自动机
	dfs_fail(0,0);//预处理fail树的信息，同时建好主席树
	for(int T=1;T<=m;T++){
		int k;
		scanf("%s%d",str+1,&k);
		int len=strlen(str+1),cnt=0;
		a[++cnt]=0;
		for(int nw=0,i=1;i<=len;i++){
			nw=ch[nw][str[i]-'a'];
			a[++cnt]=nw;
			if(flag[nw]==T) sz[nw]++;//为了不每次清空数组使用的方法
			else{
				sz[nw]=1;
				flag[nw]=T;
			}
		}
		sort(a+1,a+cnt+1,cmp);
		int cntt=cnt;
		for(int i=1;i<cnt;i++){
			int lc=lca(a[i],a[i+1]);
			a[++cntt]=lc;
			if(flag[lc]!=T){
				sz[lc]=0;//注意对于在虚树中的点如果不是关键点要清空sz
			}
		}
		sort(a+1,a+cntt+1,cmp);
		cntt=unique(a+1,a+cntt+1)-a-1;
		for(int i=1;i<cntt;i++){
			int lc=lca(a[i],a[i+1]);
			g2[lc].push_back(a[i+1]);
		}//建好虚树
		if(!check(1,k)){//小优化
			puts("0");
			for(int i=1;i<cntt;i++){
				int lc=lca(a[i],a[i+1]);
				g2[lc].clear();
			}
			continue;
		}
		int l=1,r=1e9,mid;
		while(l<=r){
			mid=l+r>>1;
			if(check(mid,k)) l=mid+1;
			else r=mid-1;
		}
		printf("%d\n",l-1);
		for(int i=1;i<cntt;i++){
			int lc=lca(a[i],a[i+1]);
			g2[lc].clear();//注意清空
		}
	}
	return 0;
}
```

## 3.后记：

写代码的时候犯了好几个小错误，最致命的是建虚树的时候无论根（这里是 $0$ 号节点）是不是关键点，都要放进去，少加了一句话调了 2h。~~警钟长鸣~~。
