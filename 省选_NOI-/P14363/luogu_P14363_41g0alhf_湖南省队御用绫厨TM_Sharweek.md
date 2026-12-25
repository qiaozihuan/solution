[看看这个？](https://www.cnblogs.com/sharweek/articles/19183899)

## 题意
略。

## 思路

定义 trie 的叶子节点为字符串末尾对应的节点，而非通常所说的叶子节点。

刚看到这道题犯了个蠢，觉得只要对于会变化的部分开个桶维护就好了。但是过不了第 $3$ 个样例。怎么会是呢？

原来实际上的 $s_{i,1},s_{i,2},t_{j,1},t_{j,2}$ 可行的充分必要条件是这样的，计 $s_{i,5}$ 为 $s_{i,1}$ 和 $s_{i,2}$ 的最长公共前缀的倒序，$s_{i,6}$ 为 $s_{i,1}$ 和 $s_{i,2}$ 的最长公共后缀，$s_{i,3}$ 为 $s_{i,1}$ 中不在最长公共前后缀的部分，$s_{i,4}$ 为 $s_{i,2}$ 中不在最长公共前后缀的部分（没错这就是我抽象的考场命名）。$t$ 同理：

- $s_{i,3}=t_{j,3},s_{j,4}=t_{j,4}$；
- $s_{i,5}$ 为 $t_{j,5}$ 的前缀，$s_{i,6}$ 为 $t_{i,6}$ 的前缀。

那不就是查前缀吗？

于是我们考虑对于每个 $\langle s_{i,3},s_{i,4}\rangle$ 二元组开个 Trie，使用 map 维护这个二元组到 Trie 根节点的映射即可。然后对每次询问分别查有哪些叶子再把查出来的取个交集就行。

需要注意的是：

- $|t_{i,1}|\neq |t_{i,2}|$ 的情况特判；
- 字典树根节点也有可能有可行解；
- 对于 $\langle s_{i,3},s_{i,4}\rangle$，需要使用 hash 后用 map<pair<ull,ull>,int> 来进行维护。然而我愚蠢地使用了 map<pair<string,string>,int> 进行维护。果然我还是没有场切紫的实力。造 recall 的大人，求求你发力吧。

复杂度似乎是 $\Theta (n\log n+L)$ 的，分别是 map 的复杂度，建 trie 的复杂度和查 trie 的复杂度，有任何错误欢迎指出。顺便球球帮我估一下 map<pair<string,string>,int> 能拿~~多少~~ $50$ 分。

upd 2025/11/9：

以上是我刚考完时想的，可正如评论区大佬所说，由于每个 trie 节点可能是多个叶子节点，所以这种做法最坏情况是 $\Theta (n\log n+L+nq)$ 的！和暴力差不多！

那么这个怎么做呢？我们知道查一个字符串的前缀是否在字典树里就是在字典树里搜这个字符串，途中经过的叶子节点都是有的前缀。那么反过来，trie 中的字符串 $s$ 如果是另一个字符串 $t$ 的前缀，那么 $s$ 的叶子节点就是 $t$ 的叶子节点的祖先，也就是说 $t$ 的叶子节点就在 $s$ 所在的叶子节点的子树中。也就是说我们要求的目标对每个 $t$ 求出有多少个前缀和后缀分别对应的叶子节点的子树中有 $t$。如果 $t$ 并不完全在 trie 里呢？只考虑在 trie 里的前缀就行了。

这个怎么求呢？我们注意到 $u$ 在 $v$ 的子树中是个偏序关系。怎么刻画这个偏序关系呢？子树问题经常使用 dfs 序进行刻画。于是我们给出每个 $u$ 的 dfs 序 $dfn_u$ 和子树大小 $siz_u$，则 $v$ 在 $u$ 的子树中的充要条件就是 $dfn_u\le dfn_v\le dfn_u+siz_u-1$。现在我们就把所求问题转换为一个二维偏序了。即对询问前缀求得一个 $v_1$，后缀求得一个 $v_2$，求有多少个 $u_1,u_2$ 满足 $u_1,u_2$ 是同一个替换的前缀和后缀的叶子节点，并且 $dfn_{u_1}\le dfn_{v_1}\le dfn_{u_1}+siz_{u_1}-1$，$dfn_{u_2}\le dfn_{v_2}\le dfn_{u_2}+siz_{u_2}-1$。一维偏序通过区间加单点查树状数组解决，另一维通过排序后在左端点处加 $1$ 右端点后一位处减 $1$ 来解决。

复杂度：$\Theta (n\log n+L+L\log L)$，实际上是小常数（瓶颈主要在于 $L\log L$，而这个是树状数组导致的）且难以跑满的。

更新了代码。

## 代码

以下是可以通过的代码：

```cpp
/*********************************************************************
    程序名: CSP-S 2025 T3 replace
    版权:
    作者: The last TM_Sharweek
    日期: 2025-11-09 21:31
    说明: 不仅 T3 假了，T2 的骗分全部超时了；T2 的骗分稍微改一下就 84，糖糖退役。
*********************************************************************/
#include <bits/stdc++.h>

#define pb push_back
#define mp make_pair
#define fst first
#define sec second

using namespace std;

using ll = long long;
using ull = unsigned long long;
using i128 = __int128;
using p_q = priority_queue<int>;

const int N = 2e5+50,L = 5e6+50;

namespace hs{
	const ull bas=29;
	ull xp[L];
	void init(){
		xp[0]=1;int n=L-10;
		for(int i=1;i<=n;i++) xp[i]=xp[i-1]*bas;
	}
	ull gethash(string s){
		ull ans=0;
		for(int i=0;i<s.size();i++) ans+=xp[i]*(s[i]-'a'+1);
		return ans;
	}
} //hash 板子，29 很好！

namespace trie{
	int son[L][26],dfn[L],siz[L],cnt,dfnt;
	int ins(int u,string s){
		if(!u) u=++cnt;
		int qwq=u;
		for(int i=0;i<s.size();i++){
			if(!son[u][s[i]-'a']) son[u][s[i]-'a']=++cnt;
			u=son[u][s[i]-'a'];
		}
		return qwq;
	}
	void dfs(int u){
		dfn[u]=++dfnt,siz[u]=1;
		for(int i=0;i<26;i++) if(son[u][i]){
			dfs(son[u][i]);siz[u]+=siz[son[u][i]];
		}
	}
	int find(int u,string s){
		for(int i=0;i<s.size();i++){
			if(!son[u][s[i]-'a']) return u;
			u=son[u][s[i]-'a'];
		}
		return u;
	}
} //trie 板子：插入字符串，查找字符串，求 dfn

namespace bit{
	int fwk[L];
	int n;
	void getn(int qwq){
		n=qwq+1;
	}
	void tadd(int l,int r,int k){
		r++;
		for(;l<=n;l+=l&-l) fwk[l]+=k;
		for(;r<=n;r+=r&-r) fwk[r]-=k;
	}
	ll tque(int u){
		ll ans=0;for(;u;u-=u&-u) ans+=fwk[u];
		return ans;
	}
} //树状数组板子，记得树状数组最长可能是 L（字典树节点个数）哦！

string ss[N],sp[N];//前缀/后缀
pair<ull,ull> bt[N];
typedef struct{
	int l,r;int pos,k;
} Node;
Node tc[N],que[N]; //(l,r)->(x,y),pos->id,k->ans
map<pair<ull,ull>,int> rts,rtp;

bool cmp1(Node a,Node b){
	return a.pos<b.pos;
}
bool cmp2(Node a,Node b){
	return a.l<b.l;
}

void mian() {
	int n,q;
	cin>>n>>q;
	for(int u=1;u<=n;u++){
		string s1,s2,s3,s4;
		cin>>s1>>s2;
		int l=s1.size(),r=-1;
		for(int i=0;i<s1.size();i++){
			if(s1[i]!=s2[i]){
				l=i;break;
			}
		}
		for(int i=s1.size()-1;i>=0;i--){
			if(s1[i]!=s2[i]){
				r=i;break;
			}
		}
		for(int i=l-1;i>=0;i--){
			ss[u].pb(s1[i]);
		}
		for(int i=r+1;i<s1.size();i++){
			sp[u].pb(s1[i]);
		}
		for(int i=l;i<=r;i++){
			s3.pb(s1[i]),s4.pb(s2[i]);
		}
		ull bt1=hs::gethash(s3),bt2=hs::gethash(s4);
		pair<ull,ull> qwq=bt[u]={bt1,bt2};
		rts[qwq]=trie::ins(rts[qwq],ss[u]),rtp[qwq]=trie::ins(rtp[qwq],sp[u]);
	}
	for(auto qwq:rts){
		trie::dfs(qwq.sec);
	}
	for(auto qwq:rtp){
		trie::dfs(qwq.sec);
	}
	for(int i=1;i<=n;i++){
		int u=trie::find(rts[bt[i]],ss[i]),v=trie::find(rtp[bt[i]],sp[i]);//按后缀的 dfn 排序处理
		tc[2*i-1].l=trie::dfn[u],tc[2*i-1].r=trie::dfn[u]+trie::siz[u]-1;
		tc[2*i-1].pos=trie::dfn[v],tc[2*i-1].k=1;
		tc[2*i]=tc[2*i-1];tc[2*i].pos=trie::dfn[v]+trie::siz[v],tc[2*i].k=-1;
	}
	for(int j=1;j<=q;j++){
		string s1,s2,s3,s4,ts,tp;
		cin>>s1>>s2;
		if(s1.size()!=s2.size()){
			que[j].k=-1;continue;
		}
		int l=s1.size(),r=-1;
		for(int i=0;i<s1.size();i++){
			if(s1[i]!=s2[i]){
				l=i;break;
			}
		}
		for(int i=s1.size()-1;i>=0;i--){
			if(s1[i]!=s2[i]){
				r=i;break;
			}
		}
		for(int i=l-1;i>=0;i--){
			ts.pb(s1[i]);
		}
		for(int i=r+1;i<s1.size();i++){
			tp.pb(s1[i]);
		}
		for(int i=l;i<=r;i++){
			s3.pb(s1[i]),s4.pb(s2[i]);
		}
		pair<ull,ull> bt1={hs::gethash(s3),hs::gethash(s4)};
		int u=trie::find(rts[bt1],ts),v=trie::find(rtp[bt1],tp);
		que[j].l=trie::dfn[v],que[j].r=trie::dfn[u],que[j].pos=j,que[j].k=0;
	}
	sort(tc+1,tc+2*n+1,cmp1);
	sort(que+1,que+q+1,cmp2);
	ll lst=1;
	bit::getn(trie::dfnt+1);
	for(int i=1;i<=q;i++){
		if(que[i].k==-1) continue;
		while(tc[lst].pos<=que[i].l&&lst<=2*n){
			bit::tadd(tc[lst].l,tc[lst].r,tc[lst].k);
			lst++;
		}
		que[i].k=bit::tque(que[i].r);
	}
	sort(que+1,que+1+q,cmp1);
	for(int i=1;i<=q;i++){
		cout<<max(que[i].k,0)<<'\n';
	}

	return;
}

void sclr() {

	return;
}

void init(){
	hs::init();
	return;
}

int main() {
//	freopen("replace.in", "r", stdin);
//	freopen("replace.out", "w", stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int _ = 1;
//	cin>>_;
	while (_-->0) {
		init();
		mian();
		sclr();
	}

	return 1004120712;//炸死你！
} //使用的是新码风，结果 1.5h 才写完
``````
