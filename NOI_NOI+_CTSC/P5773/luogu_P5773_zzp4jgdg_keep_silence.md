看到题目之后，首先想到树剖，但是每次修改后不太好维护，所以就想办法~~乱搞~~优雅的暴力，正常暴力会怎么做呢？每次修改时把每个点一直往上跳到根，这条链上的点的轻重属性都有可能改变，全部统计一下就行了。复杂度显然是 $\mathcal{O}(nq)$，很明显不能接受，那怎么优化呢？我们经过研究可以发现，由于一次只删一个点，所以每次操作之后每个点的左右儿子数量之差变化量一定不超过一，所以可以设一个常数 $B$，每 $B$ 个操作分为一块，显然只有左右儿子数量之差的绝对值小于等于 $B$ 的点有可能被修改，所以每次只处理这些点就行了，每 $B$ 次重建一次树就行了，那复杂度多少呢？我思考了一个小时，给出了一个自以为还不错的证明。

先给个引理，从下往上第一个不满足 $\Delta \leq B$ 的点的祖先都不满足。怎么证明呢？

设路径上第 $k$ 个节点是第一个不满足 $\Delta \leq B$ 的节点。
由于该节点的分叉点右子树已经大于 $B$，其祖先节点若要满足这个条件，由于左子树已经很大了，右子树肯定会更大，所以一定比让 $k$ 满足耗费的节点多。

因此，最坏情况路径上第 $k$ 个节点的所有祖先都不满足 $\Delta \leq B$

只要分叉点的小子树为 $0$ 或很小，$\Delta \leq B$，容易满足。因此路径最底端的前 $B$ 个节点都可以满足条件。

为了让第 $B+1$ 个节点也满足 $\Delta \leq B$，需要让右子树逐步增大。
设 $f(x)$ 表示距离叶子为 $B+x$ 的节点的子树大小。递推关系为：$f(x)=2 \times f(x-1) - B + 1$ 其中 $f(0)$ 为第 $B$ 个节点，$f(1)$ 为第 $B+1$ 个节点。

由递推式可知，每次高度增加，子树大小至少翻倍（$B-1$ 是常数，影响不大）。
因此，能满足 $\Delta \leq B$ 的节点数是 $B + \log_2 n$ 级别。

最优情况下，叶子到根连续满足 $\Delta \leq B$ 的节点数上界为 $B + \log_2 n$。
结构决定了递推和翻倍，无法再多挂更多满足条件的节点。
且一旦某节点不满足 $\Delta \leq B$，其祖先也都不满足。

那么一次修改的复杂度就变成了 $\mathcal{O}(B+ \log_{2}{n})$，这里默认修改次数与节点数同一个级别。每次重建总复杂度为 $\mathcal{O}(\frac{n^2}{B})$，总的复杂度就是 $\mathcal{O}(\frac{n^2}{B}+nB+n\log_{2}{n})$，均值不等式，取 $B=\sqrt{n}$，此时复杂度最小，为 $\mathcal{O}(n\sqrt{n})$。

最后给出代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int B=3050;
int n,ls[200005],rs[200005],del[200005],sz[200005],d[200005],son[200005],fa[200005],f[200005],q,p;
long long an;
void init(){
	for(int i=n;i;i--)sz[i]=sz[ls[i]]+sz[rs[i]]+1;
	for(int i=1;i<=n;i++){
		int x=fa[i];
		d[i]=sz[ls[i]]-sz[rs[i]];
		if(abs(d[i])<=B){
			x=i;
		}
		fa[ls[i]]=fa[rs[i]]=x;
		if(x==i){
			del[ls[i]]=0;
			del[rs[i]]=1;
		}else{
			del[ls[i]]=del[rs[i]]=del[i];
		}
	}
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%d%d",&ls[i],&rs[i]);
		fa[ls[i]]=fa[rs[i]]=i;
	}
	scanf("%d",&q);
	for(int i=1;i<=n;i++)f[i]=fa[i];
	for(int i=n;i;i--){
		sz[i]=sz[ls[i]]+sz[rs[i]]+1;
		if(sz[ls[i]]>=sz[rs[i]])son[i]=ls[i];
		else son[i]=rs[i];
		an+=son[i];
	}
	printf("%lld\n",an);
	for(int i=1;i<=q;i++){
		scanf("%d",&p);
		if(i%B==1)init();
		int x=fa[p];
		if(ls[f[p]]==p)ls[f[p]]=0;
		if(rs[f[p]]==p)rs[f[p]]=0;
		an-=son[p];
	    for(int i=p;x;i=fa[i],x=fa[x]){
	      	if(del[i])d[x]++;
	      	else d[x]--;
	      	an-=son[x];
	      	if(!(ls[x]+rs[x])&&!d[x])son[x]=0;
	      	if(d[x]>0)son[x]=ls[x];
	      	if(d[x]<0)son[x]=rs[x];
	      	an+=son[x];
	    }
	    printf("%lld\n",an);
	}
	return 0;
}
```
