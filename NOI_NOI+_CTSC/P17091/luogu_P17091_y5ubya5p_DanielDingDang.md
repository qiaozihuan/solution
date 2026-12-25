::::::info[简要题意]{open}
给定一个长度为 $n$ 的非负整数序列 $a$。

Sirus 需要将所有元素划分到两个可重集合 $S_1,S_2$ 中，允许其中某一集合为空。

随后 Dylan 执行 $k=\max(|S_1|,|S_2|)$ 轮操作。每轮中：
- 若 $S_1$ 非空则从 $S_1$ 中取出并删除一个数 $x$，否则令 $x=0$；
- 若 $S_2$ 非空则从 $S_2$ 中取出并删除一个数 $y$，否则令 $y=0$；
- 然后将 $x\oplus y$ 加入序列 $r$ 的末尾。

您需要分别求出以下两种游戏最终得到的最优序列 $r$：

- $\text{Game 1}$：Sirus 和 Dylan 都希望最小化 $r$ 的字典序。
- $\text{Game 2}$：Sirus 希望最大化 $r$ 的字典序，Dylan 希望最小化 $r$ 的字典序。

多测，$\sum n\le 10^6$，$0\le a_i\le 2^{30}-1$。
::::::

::::::info[$\text{Game 1}$ 解法]

由于两人合作，Sirus 在划分 $S_1,S_2$ 时可以预先指定哪些元素应当互相配对，并将每一对中的两个元素分别放入两个集合中；而 Dylan 也会按照同一目标选择最优的取出顺序。因此，游戏过程可以转化为：对于整个数组构成的多重集合 $\{a_i\}$，先做若干次配对操作，每次取出两个不同位置上的数 $x,y$，向 $r$ 中加入 $x\oplus y$；之后再把剩下的数逐个加入 $r$。

所有配对产生的异或值可以按升序进入 $r$，剩余单点值也可以按升序进入 $r$。因此只需要决定当前是否继续配对，以及若继续配对，应当选择哪一类数对。

设当前剩余多重集合为 $S$。记 $m=\min S$，即当前若停止配对，下一位能输出的最小单点值；记 $g=\min_{x,y\in S}(x\oplus y)$，其中 $x,y$ 是 $S$ 中两个不同位置的元素，数值可以相同。$g$ 代表了当前若继续配对，下一位能输出的最小异或值。若当前不足两个元素，则认为 $g=+\infty$。

:::::info[$g>m$]

此时应该立即停止配对，将剩余元素升序输出。

因为若继续配对，下一位至少为 $g$；若停止，下一位为 $m$。由于 $m<g$，停止后得到的序列字典序严格更小。

:::::

:::::info[$g<m$]

此时应该继续配对，并且只要还存在异或值为 $g$ 的数对，就应当继续配掉。

因为继续配对可以让下一位变成 $g$，而立即停止的下一位是 $m$，有 $g<m$。并且删除元素不会产生新的更小异或对，所以之后的最小异或值不会小于当前的 $g$。因此尽量多输出当前最小的 $g$ 一定不劣。

若 $g=0$，这些配对只能来自相同数值的元素，直接对重复元素两两配对即可。若 $g>0$，每个值 $x$ 的配对对象只能是 $x\oplus g$，不同值类之间互不干扰，因此任意选择当前异或值为 $g$ 的数对配掉即可。

:::::

:::::info[$g=m>0$]

此时继续配对和停止配对的下一位都是 $m$，但继续配对更优。只要还存在异或值为 $m$ 的数对，就应当继续配掉。

因为任何异或值为 $m$ 的配对都不会消耗值为 $m$ 的元素。若某个值为 $m$ 的元素与 $y$ 配对得到 $m$，则有 $m\oplus y=m$，推出 $y=0$，这与当前最小值 $m>0$ 矛盾。

所以配出一个 $m$，等价于用两个大于 $m$ 的元素换来一个新的 $m$，而原本集合中的所有 $m$ 仍然保留。这样会增加答案前缀中 $m$ 的数量，字典序严格优于立即停止。

:::::

:::::info[$g=m=0$ 且 $S$ 中仍然存在非零元素]

若存在某个非零值 $x$ 满足出现次数至少为 $2$，则应该先把这样的非零重复元素尽量两两配对。

因为每配掉两个 $x$，会向答案中加入一个 $0$，并且不会减少集合中原有 $0$ 的数量，于是答案前缀中的 $0$ 会增加，字典序严格变小。

等所有非零重复元素都被尽量配掉后，若集合中仍然同时存在 $0$ 和非零元素，则应该停止配对，将剩余元素升序输出。

因为此时若配掉两个 $0$，虽然会先输出一个 $0$，但剩余单点 $0$ 的数量减少了 $2$，答案前缀中的 $0$ 总数反而减少 $1$。由于后面仍有非零元素，少一个前缀 $0$ 会使字典序变大。因此不能继续配对 $0$。

:::::

:::::info[$g=m=0$ 且 $S$ 中所有元素均为 $0$]

此时应该继续配对，并且尽量多配。

因为无论如何答案中都只会出现 $0$，字典序比较到最后时，真前缀更小。因此应当尽量减少最终序列长度，也就是尽量多地把两个 $0$ 配成一个 $0$。

:::::

综上，我们得到了一个完整正确的贪心做法。

:::::info[维护方式]

唯一较难动态维护的是当前最小异或对 $g$。使用经典结论：若所有数互不相同，则最小异或值一定出现在排序后相邻的两个数之间。

> 结论证明：设最小异或对为 $x<z$，且它们在排序后不相邻，则存在 $y$ 满足 $x<y<z$。设 $x,z$ 的最高不同位为 $h$。则 $x$ 的第 $h$ 位为 $0$，$z$ 的第 $h$ 位为 $1$，而 $y$ 必然与 $x$ 或 $z$ 中至少一个在第 $h$ 位及更高位上相同，从而 $x\oplus y$ 或 $y\oplus z$ 小于 $x\oplus z$，矛盾。因此最小异或对一定相邻。$\square$

利用这一结论，我们只需考虑所有相邻对即可。由于每个元素只会被删除 $1$ 次，用一个 $\text{set}$ 维护所有相邻对即可做到 $\mathcal{O}(n\log n)$。

:::::

::::::
::::::info[$\text{Game 2}$ 解法]

若所有元素完全相同，则单独处理。否则，定义 $d$ 为 $a$ 中元素存在差异的最高二进制位。

:::::info[Sirus 的划分策略]

记 $L$ 为 $a$ 中所有第 $d$ 位为 $0$ 的数构成的集合，$R$ 为数列中所有第 $d$ 位为 $1$ 的数构成的集合。

当所有元素完全相同时，最优策略显然为 $S_1=\{a_i\},S_2=\emptyset$。

::::info[证明]
设所有元素均为 $c$。
- 当 $c>0$ 时，若 $S_1,S_2$ 均非空，则 Dylan 显然可以通过在 $S_1,S_2$ 中分别选择一个元素进行操作，此时 $r_1=0$；而若 $S_1=\{a_i\},S_2=\emptyset$，则 $r_1=c$。显然后者更优。
- 当 $c=0$ 时，无论如何操作，加入 $r$ 的值都是 $0$，此时 Sirus 要试图最大化序列 $r$ 的长度。显然，两边非空时长度 $<n$，而一边为空时长度 $=n$。显然后者更优。$\square$

::::

令 $P=\lfloor\frac{a_i}{2^{d+1}}\rfloor$。由于 $d$ 是最高差异位，$P$ 对所有 $i$ 相同。若 $P>0$，则称存在公共非零高位前缀。当所有元素存在某个公共非零高位前缀 $P$ 时，最优策略依然是 $S_1=\{a_i\},S_2=\emptyset$。

::::info[证明]
由于所有元素存在某个公共非零高位前缀，因此 $\min(a)\ge 2^{d+1}$。

当 Sirus 采取一边为空的方案时，显然最终 Dylan 得到的序列 $r$ 即为原数组 $a$ 从小到大排序后的结果 $\text{sort}(a)$。

考虑任意两边都非空的划分 $S_1,S_2$。由于两边均非空，因此 Dylan 必须选择某个 $u\in S_1,v\in S_2$ 进行配对，将其填入 $r$ 的开头。此时由 $d$ 的定义可知 $u\oplus v<2^{d+1}$，因此 $u\oplus v<\min(a)$。

因此，一边为空的方案能使 $r$ 字典序更大。$\square$
::::

当所有元素不存在公共非零高位前缀 $P$ 时，最优策略为 $S_1=L,S_2=R$。

::::info[证明]

对于任意 $u\in L,v\in R$，由 $d$ 的定义可知 $u\oplus v\ge 2^d$。因此 $S_1=L,S_2=R$ 时 $r_1\ge 2^d$。

显然此时一边为空的方案不优，因为 $P=0$，所以 $d$ 是所有元素的最高可能置位；又因为 $L$ 非空，任取 $x\in L$，都有 $x<2^d$，从而 $\min(a)<2^d$。

若此时两边均非空，设该划分为 $S_1,S_2$。令 $L_1=L\cap S_1,L_2=L\cap S_2,R_1=R\cap S_1,R_2=R\cap S_2$。如果 $L_1,L_2$ 都非空，那么 Dylan 可以在第一轮选择一对同属于 $L$ 的元素配对，此时对于 $u\in L,v\in L$，必有 $u\oplus v<2^d$；$R_1,R_2$ 同理。因此，$L$ 中的元素必须全部在同一边，$R$ 中的元素必须全部在同一边。

综上所述，唯一可能最优的非平凡划分是 $S_1=L,S_2=R$，或交换两边 $S_1=R,S_2=L$。二者等价。$\square$
::::

:::::

:::::info[Dylan 的配对策略]

事实上，我们可以直接在 Trie 上贪心配对。

具体来说，将 $S_1$ 中的数插入 $T_1$，将 $S_2$ 中的数插入 $T_2$，每个节点维护子树中剩余元素数量。设当前处理第 $b$ 位，两个集合在这一位上分别分成 $A_0,A_1$ 和 $B_0,B_1$。若配对 $A_0$ 与 $B_0$、$A_1$ 与 $B_1$，则当前位异或为 $0$；若配对 $A_0$ 与 $B_1$、$A_1$ 与 $B_0$，则当前位异或为 $1$。

因为第 $b$ 位比所有更低位都重要，所以一定要优先产生当前位为 $0$ 的异或值。因此递归时先匹配 $A_0$ 与 $B_0$、$A_1$ 与 $B_1$，再匹配 $A_0$ 与 $B_1$、$A_1$ 与 $B_0$。递归到底时，若两个叶子中分别剩余 $c_1,c_2$ 个数，则可以配出 $t=\min(c_1,c_2)$ 对，将当前确定的异或值加入答案数组 $t$ 次，并从两边各删去 $t$ 个数。递归返回时重新维护 Trie 节点的剩余数量。

每匹配好一对 $(x,y)$ 后，把 $x\oplus y$ 插入答案数组中。最后再将答案数组排序，并顺次插入剩余没有配对的元素即可。

该做法的正确性容易用归纳证明，此处不再赘述。

这个做法复杂度为 $\mathcal{O}(n\log V+n\log n)$。

::::info[提示]

这里也存在其他分治算法，基本与 Trie 贪心匹配的过程等价。但如果您的分治算法需要传 $\text{vector}$ 为参并在分治过程中不断对多个 $\text{vector}$ 进行分裂重组，常数很大。尽管本题时限很大，但仍不保证这类实现方法可以通过。

::::

:::::

::::::

::::::info[参考实现]
```cpp lines=119-119 line-numbers
#include <bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
using namespace std;
using namespace __gnu_pbds;
#define F(i, a, b) for (int i = (a); i <= (b); i ++ )
#define DF(i, a, b) for (int i = (a); i >= (b); i -- )
inline void chkmin(int& a, int b) { if (a > b) a = b; }
inline void chkmax(int& a, int b) { if (a < b) a = b; }
typedef pair<int,int> PII;
const int N=1000010,mod=1e9+7,INF=2e9;
int n,a[N],nxt[N],pre[N];
struct QNode{
    int x,p1,p2;
    bool operator<(const QNode&_)const{
        if(x^_.x)return x<_.x;
        bool f1=!a[p1]&&!a[p2];
        bool f2=!a[_.p1]&&!a[_.p2];
        if(f1^f2)return !f1;
        if(p1^_.p1)return p1<_.p1;
        return p2<_.p2;
    }
};
struct Trie{
	vector<int> son[2],sz;
	inline int newnode(){son[0].push_back(0),son[1].push_back(0),sz.push_back(0);return (int)sz.size()-1;}
	inline void init(){son[0].clear(),son[1].clear(),sz.clear();newnode();newnode();}
	inline void insert(int x){
		int u=1;sz[u]++;
		DF(i,30,0){
			int cur=x>>i&1;
			if(!son[cur][u]){
				int t=newnode();
				son[cur][u]=t;
			}
			u=son[cur][u],sz[u]++;
		}
	}
	inline void pushup(int u){sz[u]=sz[son[0][u]]+sz[son[1][u]];}
}A,B;
tree<QNode,null_type> st;
multiset<int> s;
vector<int> r,rest;
inline void peidui(){
    auto [x,p1,p2]=*st.begin();
    r.push_back(x);
    st.erase(st.find((QNode){x,p1,p2}));
    if(pre[p1]!=-INF)st.erase(st.find((QNode){a[pre[p1]]^a[p1],pre[p1],p1}));
    if(nxt[p2]!=INF)st.erase(st.find((QNode){a[nxt[p2]]^a[p2],p2,nxt[p2]}));
    s.erase(s.find(a[p1])),s.erase(s.find(a[p2]));
    if(pre[p1]!=-INF&&nxt[p2]!=INF)st.insert((QNode){a[pre[p1]]^a[nxt[p2]],pre[p1],nxt[p2]});
    if(pre[p1]!=-INF)nxt[pre[p1]]=nxt[p2];
    if(nxt[p2]!=INF)pre[nxt[p2]]=pre[p1];
}
inline int game1(){
    st.clear();s.clear();r.clear();
    F(i,1,n)s.insert(a[i]);
    F(i,1,n)pre[i]=i-1,nxt[i]=i+1;
    pre[1]=-INF,nxt[n]=INF;
    F(i,2,n)st.insert((QNode){a[i-1]^a[i],i-1,i});
    while(s.size()){
        int m=*s.begin(),g=INF,p1=0,p2=0;
        if(st.size())g=st.begin()->x,p1=st.begin()->p1,p2=st.begin()->p2;
        if(g<m||g==m&&g>0){peidui();continue;}
        if(g>m)break;
        if((*s.rbegin())!=0&&a[p1]!=0||*s.rbegin()==0)peidui();
        else break;
    }
    for(auto i:s)r.push_back(i);
    int res=0;F(i,0,(int)r.size()-1)(res+=1ll*(i+1)*(r[i]+1)%mod)%=mod;
    return res;
}
void dfs(int u,int v,int b,int base){
	if(!u||!v||!A.sz[u]||!B.sz[v])return;
	if(b<0){
		int t=min(A.sz[u],B.sz[v]);
		F(i,1,t)r.push_back(base);
		A.sz[u]-=t,B.sz[v]-=t;
		return;
	}
	for(auto [x,y]:{(PII){0,0},(PII){1,1},(PII){0,1},(PII){1,0}})
		dfs(A.son[x][u],B.son[y][v],b-1,base+(1<<b)*(x^y));
	A.pushup(u),B.pushup(v);
}
void dfs2(Trie& T,int u,int b,int base){
	if(!u||!T.sz[u])return;
	if(b<0) { while(T.sz[u]--)rest.push_back(base); return;}
	for(auto x:{0,1})dfs2(T,T.son[x][u],b-1,base+(1<<b)*x);
}
inline int work(vector<int>& S1,vector<int>& S2,int msdiff){
	A.init(),B.init();
	for(auto i:S1)A.insert(i);for(auto i:S2)B.insert(i);
	r.clear(),rest.clear();
	dfs(1,1,30,0);dfs2(A,1,30,0),dfs2(B,1,30,0);
	sort(r.begin(),r.end()),sort(rest.begin(),rest.end());for(auto i:rest)r.push_back(i);
	int res=0;F(i,0,(int)r.size()-1)(res+=1ll*(i+1)*(r[i]+1)%mod)%=mod;
	return res;
}
inline int calc(){int res=0;F(i,1,n)(res+=1ll*i*(a[i]+1)%mod)%=mod;return res;}
inline int game2(){
    vector<int> v1,v2;
    int msdiff=a[1]==a[n]?-1:63-__builtin_clzll(a[1]^a[n]),res=0;
    if((a[1]>>(msdiff+1))>0||msdiff==-1)return calc();
    else F(i,1,n)if(a[i]>>msdiff&1)v1.push_back(a[i]);else v2.push_back(a[i]);
    return work(v1,v2,msdiff);
}
inline void solve(){
    cin>>n;F(i,1,n)cin>>a[i];sort(a+1,a+n+1);
    cout<<game1()<<" "<<game2()<<"\n";
}
int main()
{
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    int T;cin>>T;
    while(T--)solve();        
    return 0;
}
/*
Sirus and Dylan, wish you both have a bright future.
*/
```
::::::
