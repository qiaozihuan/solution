纪念一下第一道正赛场上想出来的黑题，虽然因为没调出来这题导致 Day 1 崩了。不知道会不会降紫。

答案显然满足二分的性质，考虑二分答案。答案大于等于 $mid$ 当且仅当存在 $0\le x<2^k$ 使得：

+ $\forall i,a_i+x\ge mid$
+ $\sum\limits_{a_i\text{ xor }x<mid}b_i\le m$

第一个条件即为：被定向加强的水晶在秘术后的魔力值大于等于 $mid$（对于未被定向加强的水晶，由于 $a+x=(a\text{ xor }x)+2(a\text{ and }x)\ge (a\text{ xor }x)\ge mid$，其也满足该不等式，因此 $i$ 取遍 $1$ 到 $n$ 即可）。

第二个条件即为：对于满足 $a_i\text{ xor }x<mid$ 的水晶，其必须被定向加强，且消耗的总体力值小于等于 $m$。

记 $mn$ 为 $a$ 序列最小值，则第一个条件即为 $x\ge mid-mn$。对于第二个条件，对于某个 $a_i$，满足 $a_i\text{ xor }x<mid$ 的 $x$ 是 $k$ 段区间，在 Trie 树上子树加即可。具体地，在插入 $a_i$ 时，对于 Trie 上一子树：

+ 若 $mid$ 的该位为 $1$，则该位与 $a_i$ 相同的子树须打上加 $b_i$ 标记，递归考虑该位与 $a_i$ 不同的子树。
+ 若 $mid$ 的该位为 $0$，则该位与 $a_i$ 不同的子树均不需要加 $b_i$，递归考虑该位与 $a_i$ 相同的子树。

按上述做法建出 Trie，搜索是否存在标记和小于等于 $m$ 且位置大于等于 $mid-mn$ 的位置即可，时间复杂度 $O(nk^2)$，期望得分 72 pts。考场上我实现了该做法，但是建 $k$ 次 Trie 太慢了，只得到了 32 pts。

考虑优化该做法。由于每次的 $mid$ 不同导致建树时递归方向不同，每次建出的 Trie 也是不同的，难以优化复杂度。对于位运算，按位确定答案通常是比二分更好的选择，将二分改为从高到低确定答案的每一位，在确定更高位后，若这一位填 $1$ 合法则填 $1$，否则填 $0$，其本质与二分相同，此时复杂度仍为 $O(nk^2)$。

检查第 $q$ 位是否合法时，我们将更低位均视为 $0$，因此不必建出 Trie 树比 $q$ 层还深的地方（那些地方不会进行加法操作）。注意到 Trie 树前 $q$ 层的形态只和答案的前 $q$ 位有关，也就是说此时的 Trie 树只是上一次检查建出的 $q-1$ 层 Trie 树扩展一层叶子得到的。因此在按位确定答案时逐层建出 Trie 即可。时间复杂度 $O(nk)$。场上没调出来，T3 爆蛋了。

代码细节有点多，其中 $mxpos$ 维护不在当前叶子子树中且标记和小于等于 $m$ 的最大 $x$，存在合法 $x$ 当且仅当叶子子树内存在合法 $x$ 或 $mxpos\ge ans-mn$。注意特判掉可以定向加强所有水晶的情况（此时答案为 $mn+2^k-1$，可能大于等于 $2^k$，难以在 Trie 树上处理）。实现时无需建出 Trie，维护叶子即可，空间复杂度 $O(n)$。
```cpp
#include<bits/stdc++.h>
namespace IO{
const int L=(1<<20)+30;
char buf[L],*s,*t,pbuf[L],*p=pbuf;
#define gf() (s==t&&(s=buf)==(t=buf+fread(buf,1,L,stdin))?-1:*s++)
void fl(){fwrite(pbuf,1,p-pbuf,stdout),p=pbuf;}
void pf(char c){if(p-pbuf==L) fl();*p++=c;}
template<typename T>void rd(T&x){
	x=0;char c=gf();
	while(c<48) c=gf();
	while(c>=48) x=x*10+(c^48),c=gf();
}
void wt(__int128 x){
	static int st[40],tp;
	do st[++tp]=x%10,x/=10;while(x);
	while(tp) pf(st[tp--]|48);
	pf(10);
}
}
using IO::rd;
using IO::wt;
using namespace std;
const int N=100005;
int T,n,m,k,b[N],pos[N],idx,id[N*2];
__int128 a[N],mn,ans,mxpos,_mxpos;
long long val[N],_val[N*2];
bitset<N*2>vis;
bool flg;
#define E(x) (__int128(1)<<x)
#define ls (p<<1)
#define rs (ls|1)
#define K(a) ((a>>(x+1))<<(x+1))
void calc(int x,int t){
	// 令 ans 的第 x 位为 t，扩展一层 Trie。
	_mxpos=mxpos,flg=0;
	for(int p=0;p<idx;++p) vis[ls]=vis[rs]=0,_val[ls]=_val[rs]=val[p];
	for(int i=1,u,p;i<=n;++i)
		if(u=a[i]>>x&1,p=pos[i],t)
			_val[ls|u]+=b[i],vis[ls|(u^1)]=1;
		else vis[ls|u]=1;
	// 计算此时是否合法。
	__int128 r=E(x);
	for(int i=1,p;i<=n;++i){
		p=pos[i];
		if(vis[ls]) flg|=_val[ls]<=m&&K(a[i])+r>ans-mn;
		else if(_val[ls]<=m) _mxpos=max(_mxpos,K(a[i])+r-1);
		if(vis[rs]) flg|=_val[rs]<=m&&K(a[i])+r*2>ans-mn;
		else if(_val[rs]<=m) _mxpos=max(_mxpos,K(a[i])+r*2-1);
	}
}
void upd(int x,int t){
	// 将刚刚扩展的一层作为新的叶子。
	int _idx=0;mxpos=_mxpos;
	for(int i=0;i<idx*2;++i) if(vis[i]) id[i]=_idx++;
	for(int i=1,u,p;i<=n;++i)
		if(u=a[i]>>x&1,p=pos[i],t)
			val[pos[i]=id[ls|(u^1)]]=_val[ls|(u^1)],a[i]^=E(x);
		else val[pos[i]=id[ls|u]]=_val[ls|u];
	idx=_idx;
}
void work(){
	long long sum=ans=0;
	rd(n),rd(m),rd(k),mn=E(k);
	for(int i=1;i<=n;++i) rd(a[i]),mn=min(mn,a[i]);
	for(int i=1;i<=n;++i) rd(b[i]),sum+=b[i];
	if(sum<=m) return wt(mn+E(k)-1);
	mxpos=-1,val[0]=0,idx=1,memset(pos+1,0,n*4);
	for(int i=k-1;~i;--i){
		ans^=E(i),calc(i,1);
		if(_mxpos<ans-mn&&!flg) ans^=E(i),calc(i,0);
		upd(i,ans>>i&1);
	}
	wt(ans);
}
int main(){
	freopen("xor.in","r",stdin);
	freopen("xor.out","w",stdout);
	rd(T),rd(T);
	while(T--) work();
	return IO::fl(),0;
}
```
