## Abstract
给出了根号做法时间复杂度的简要证明。
## 解题思路
每删除一个叶子，只会影响到它到根的链上的点的重儿子选择。
### 暴力
那么有一种暴力的写法：从叶子开始向上逐个修改子树大小，再判断重儿子是否变化即可。

时间复杂度约为 $O(qh)$，$h$ 表示树高。

由于这是一道 2016 年的题，所以我们推断大部分数据里的二叉树是随机生成的，很弱。结合[学习 FHQ-Treap 的经验](https://oi-wiki.org/ds/treap/)，可以大胆地提出一个~~暴论~~：$h$ 的期望是 $O(\log{n})$ 的，总的期望时间复杂度约为 $O(q\log{n})$，最坏 $O(qn)$。

实测可以骗到 [70pts](/record/161140147)。
### 优化
考虑优化上述过程。

对操作分块，记块长为 $B$。

定义 $siz_i$ 是以 $i$ 为根的子树大小，$dif_i=siz_{son_{i,0}}-siz_{son_{i,1}}$ ,即两儿子的子树大小之差。
 
由定义可知，一个节点 $i$ 的重儿子发生变化的充要条件，即为 $dif_i$ 的符号发生变化。

对于每块 $B$ 次操作，只有 $|dif_i|\le B$ 的节点的重儿子可能发生变化，我们只需考虑这些节点（称其为关键点）的重儿子变化即可。结论是显然的。

同时，每块 $B$ 次操作之前都需要重新 dfs，计算 $dif$，保证答案的正确性。

重构部分的时间复杂度显然为 $O(\frac{qn}{B})$。

前半部分的时间复杂度并不显然，需要证明。

设关键点数量为 $l$。

考虑链上全部都是关键点的情况。

为了使链尽可能长，考虑让沿路的 $dif$ 形如 $1,2,3,\cdots$ 的方式增长，过程中突然扩大变小都会造成使用点数增多，不够优。那么这样构造出来的树大小约为 $\frac{(l-1)l}{2}$，是 $O(l^2)$ 的。树的大小又可以表示为 $n$，所以有 $l^2\le n$，可得 $l$ 是 $O(\sqrt{n})$ 的。

所以，删除操作的时间复杂度是 $O(ql)=O(qB)$

总的时间复杂度是 $O(qB+\frac{qn}{B})$，由基本不等式可知，$qB+\frac{qn}{B}\ge 2q\sqrt{n}$，当且仅当 $B=\sqrt{n}$ 时取等。

所以块长 $B=\sqrt{n}$，时间复杂度 $O(q\sqrt{n})$，在此基础上微调块长可以减小常数。
## 参考代码
```cpp
#include<iostream>
#include<cmath>
using namespace std;
typedef long long ll;
const int N=2e5+10;
int tabs(int x){return (x<0)?(-x):x;}
int son[N][2],top[N][2];
int siz[N],dif[N],fa[N],hson[N];
int rt,n,q,len;
ll ans;
bool is_key[N],is_son[N];
void dfs1(int x){
	if(!x) return;
	if(son[x][0]) fa[son[x][0]]=x;
	if(son[x][1]) fa[son[x][1]]=x;
	dfs1(son[x][0]),dfs1(son[x][1]);
	siz[x]=siz[son[x][0]]+siz[son[x][1]]+1;
	dif[x]=siz[son[x][0]]-siz[son[x][1]];
	is_key[x]=tabs(dif[x])<=len;
}
void dfs2(int x,int tpx1,int tpx2){
	if(!x) return;
	top[x][0]=tpx1,top[x][1]=tpx2;
	if(is_key[x]) dfs2(son[x][0],x,0),dfs2(son[x][1],x,1);
	else dfs2(son[x][0],tpx1,tpx2),dfs2(son[x][1],tpx1,tpx2);
}
void upd(int x){
	if(!top[x][0]) return;
	ans-=hson[top[x][0]];
	if(top[x][1]) dif[top[x][0]]++;
	else dif[top[x][0]]--;
	if(dif[top[x][0]]) hson[top[x][0]]=(dif[top[x][0]]>=0)?son[top[x][0]][0]:son[top[x][0]][1];
	ans+=hson[top[x][0]];
	upd(top[x][0]);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>son[i][0]>>son[i][1];
		is_son[son[i][0]]=is_son[son[i][1]]=1;
	}
	for(int i=1;i<=n;i++){
		if(!is_son[i]){
			rt=i;
			break;
		}
	}
	cin>>q;
	len=sqrt(q);
	dfs1(rt),dfs2(rt,0,0);
	for(int i=1;i<=n;i++){
		hson[i]=(dif[i]>=0)?son[i][0]:son[i][1];
		ans+=hson[i];
	}
	cout<<ans<<'\n';
	for(int i=1;i<=q;i++){
		int p;
		cin>>p;
		upd(p);
		if(son[fa[p]][0]==p) son[fa[p]][0]=0;
		else son[fa[p]][1]=0;
		if(!dif[fa[p]]) ans-=p;
		cout<<ans<<'\n';
		if(i%len==0) dfs1(rt),dfs2(rt,0,0);
	}
	return 0;
}
```
[AC record](/record/236592800)

Written by [toolong114514](/user/477821) on 2025/9/23.
