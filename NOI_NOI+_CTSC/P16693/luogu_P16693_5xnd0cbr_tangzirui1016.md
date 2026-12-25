~~时津风的题还是不行啊。~~ **暴标算真爽**。

本题解采用的做法是字典树加 Manacher 加虚树，假设 $n,q,|S|$ 同阶，那么可以做到 $O(n\log_2{n})$ 的复杂度。~~不是根号怎么跑得这么快？~~ 看不懂时津风 PAM 做法。

首先题目给出的限制特别坑也很良心？首先可以用 Manacher 求出回文前缀。那么接下来就要看这个回文前缀是否是 border 了。

为什么说它良心呢？因为回文的条件使得我们将这个串反过来跑判断它是否是一段前缀即可。因为回文使得这样变得可行。也就是时津风说的原条件等价于 $pre(s,len)=pre(rev(s),len)$。

那么我们把原串和反串建到字典树上，每个节点维护一个权值 $A$ 和 $B$ 分别表示这个节点在原串字符经过的次数和反串经过的次数。那么对于一个回文前缀（也就是字典树上的一个节点），它对答案的贡献是 $A_uB_ulen_u$。

那么首先有个比较暴力的做法，用线段树维护，每次用树剖，把这些点删掉，这个复杂度是 $O(n\log_2^2{n})$，并且常数也比较大。

想想我们现在本质是要干什么，给一个树，每个点有权值 $A_u,B_u,C_u$，每次会给一条根到点的路径上的点的权值 $A$ 或 $B$ 减去 $1$，每次求全局的答案。想要做到单 log，我们不能用树剖，只能另寻出路。

首先大概会想到一个欧拉序维护技巧，因为注意到只有修改一条根到点的路径。但是这样对于一个数组而言是可行的，但是对于多个数组点乘的形式不太方便维护（因为你括号匹配**删除贡献是错误的**）。

然后我大概陷入迷茫了十多分钟，难道真的没有更优的复杂度了吗？突然，我发现题目的限制和虚树很像！都是保证了总查询点数的范围。而且每次修改都没有后效性。

那么我们可以建虚树啊，然后差分，把修改标记打在点上，在虚树上，每个点权值的变化量即为子树内的标记之和。考虑修改后对答案的变化量，首先考虑虚树上一条边，**这条边蕴含的点的修改和这条边下面的点（离根更远的点）是一样的**！考察权值变化量，假设一个点 $A$ 要减 $x$，$B$ 要减 $y$，那么变化后为 $(A-x)(B-y)C=ABC-yAC-xBC+xyC$，也就是我们要维护一个点到根的所有点的 $C,AC,BC$ 之和。 那么根据前面说的，这就查询这条边的和即可。这样时间复杂度的瓶颈在于建虚树，复杂度为 $O(n\log_2{n})$，常数较小。

可能讲的不是很清楚，欢迎各位在讨论区或私信讨论。

::::success[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=3e5+5,M=6e5+5,K=26;
int n,q,k;
int a[N],b[M],g[M];
int endid[N][2];
string s[N];
char ch[M];
bool ok[M],can[M]; //can[u] 根到u是否回文 
ll val[M][2];
int tr[M][K],tot=1;
vector<int>e[M],E[M]; 
inline int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0' || ch>'9') f=(ch=='-'?-f:f),ch=getchar();
	while(ch>='0' && ch<='9') x=(x<<3)+(x<<1)+ch-'0',ch=getchar();
	return x*f; 
}
void insert(string t,int id,int op,bool *ok){
	int p=1;
	for(int i=0;i<t.size();i++){
		int c=t[i]-'a';
		if(!tr[p][c]){
			tr[p][c]=++tot;
			can[tot]=ok[i];
			e[p].push_back(tot);
		} 
		p=tr[p][c];
		val[p][op]++;
	}
	endid[id][op]=p;
}
void Manacher(string t){
	int len=t.size()<<1;
	for(int i=0;i<=len;i++) ch[i]=(i&1?t[i>>1]:'#');
	for(int i=0,r=0,c=0;i<=len;i++){
		int now=(r>=i?min(g[c*2-i],r-i):0);
		while(i+now<=len && i-now>=0 && ch[i+now]==ch[i-now]) now++;
		if(i+now>r) c=i,r=i+now;
		g[i]=now;
		if(now==i+1) ok[(i+now-1)/2-1]=1;
	}
}
void calc(string s,int id){
	Manacher(s);
	insert(s,id,0,ok);
	for(int i=0;i<s.size();i++) ok[i]=0;
	reverse(s.begin(),s.end());
	Manacher(s);
	insert(s,id,1,ok);
	for(int i=0;i<s.size();i++) ok[i]=0;
}
int siz[M],f[M],son[M],dep[M];
int dfn[M],top[M],pos;
ll ABC[M],AC[M],BC[M],C[M];
ll deltaA[M],deltaB[M];
ll ans,delta;
void dfs1(int u,int fa){
	f[u]=fa,dep[u]=dep[fa]+1;
	C[u]=can[u]*(dep[u]-1)+C[fa];
	AC[u]=val[u][0]*can[u]*(dep[u]-1)+AC[fa];
	BC[u]=val[u][1]*can[u]*(dep[u]-1)+BC[fa];
	ABC[u]=val[u][0]*val[u][1]*can[u]*(dep[u]-1)+ABC[fa];
	ans+=val[u][0]*val[u][1]*can[u]*(dep[u]-1);
	siz[u]=1;
	for(int v:e[u]){
		dfs1(v,u);
		siz[u]+=siz[v];
		if(siz[v]>siz[son[u]]) son[u]=v;
	}
}
void dfs2(int u,int t){
	dfn[u]=++pos,top[u]=t;
	if(son[u]) dfs2(son[u],t);
	for(int v:e[u]){
		if(v!=son[u]) dfs2(v,v);
	}
}
int lca(int x,int y){
	while(top[x]!=top[y]){
		if(dep[top[x]]>=dep[top[y]]) x=f[top[x]];
		else y=f[top[y]];
	}
	return dep[x]<dep[y]?x:y;
}
int stk[M],Top;
void build(){
	int len=k<<1;
	for(int i=1;i<=k;i++){
		b[i]=endid[a[i]][0],b[k+i]=endid[a[i]][1];
		deltaA[b[i]]++;
		deltaB[b[k+i]]++;
	}
	sort(b+1,b+len+1,[](int x,int y){return dfn[x]<dfn[y];});
	len=unique(b+1,b+len+1)-b-1;
	stk[Top=1]=1;
	for(int i=1;i<=len;i++){
		int lc=lca(stk[Top],b[i]);
		while(Top>1 && dfn[stk[Top-1]]>=dfn[lc]){
			E[stk[Top-1]].push_back(stk[Top]);
			Top--;
		}
		if(stk[Top]!=lc){
			E[lc].push_back(stk[Top]);
			stk[Top]=lc;
		}
		stk[++Top]=b[i];
	}
	while(Top>1){
		E[stk[Top-1]].push_back(stk[Top]);
		Top--;
	}
}
void dfs3(int u){
	for(int v:E[u]){
		dfs3(v);
		delta=delta-deltaA[v]*(BC[v]-BC[u])-deltaB[v]*(AC[v]-AC[u])+deltaA[v]*deltaB[v]*(C[v]-C[u]);
		deltaA[u]+=deltaA[v];
		deltaB[u]+=deltaB[v];
	}
}
void clear(int u){
	deltaA[u]=deltaB[u]=0;
	for(int v:E[u]) clear(v);
	E[u].clear();
}
int main(){
	// ios::sync_with_stdio(0);
	// cin.tie(0);
	n=read();
	for(int i=1;i<=n;i++) cin>>s[i];
	for(int i=1;i<=n;i++) calc(s[i],i); 
	dfs1(1,0),dfs2(1,1);
	q=read();
	for(int i=1;i<=q;i++){
		k=read();
		for(int j=1;j<=k;j++) a[j]=read();
		build();
		delta=0;
		dfs3(1);
		cout<<ans+delta<<'\n';
		clear(1);
	}
	return 0;
} 
```

::::
