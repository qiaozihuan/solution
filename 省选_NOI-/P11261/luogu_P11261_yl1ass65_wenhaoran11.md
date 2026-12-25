刚学笛卡尔树写个题解来巩固一下。
## 笛卡尔树
因为这道题是当作模板来写的，所以先写一下笛卡尔树，会的直接看下面就行。

笛卡尔树的特征为坐标编号满足堆的性质，节点的值满足二叉搜索树的性质。

考虑建树，因为编号满足堆的性质，所以新加入的点一定是在右链上，我们用一个栈来维护。

因为节点值要满足二叉搜索树的性质，所以我们每次找到第一个小于等于当前要加入进来的 $i$ 节点的值的位置，这样 $i$ 就变成了他的右儿子，底下的所有点就变成了 $i$ 的左子树，这样就建完了。
```cpp
for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
		if(tp==0){
			st[++tp]=i;
			continue;
		}
		int cnt=tp;
		while(cnt&&a[st[cnt]]>a[i]){
			cnt--;
		}
		if(cnt==tp){
			rs[st[cnt]]=i;
		}else{
			rs[st[cnt]]=i;
			ls[i]=st[cnt+1];
		}
		tp=cnt;
		st[++tp]=i;
	}
```
## 本题题解
我们建一个小根堆的笛卡尔树，那么对于节点 $u$，它的左子树和右子树上的所有节点高度一定都比 $a_u$ 大，所以他高度的区间就是 $\lceil \frac{p}{siz_u} \rceil$ 到 $a_u$，上界已经讲过了，下界就是面积除以宽的最大值，就是高的最小值了。

考虑如何统计答案，我们搜索枚举当前高度最大值 $u$，再枚举左子树选多少个参与宽的构成，设选了 $i$ 个。那么他的宽度下界也就是 $\max\left(i+1, \left\lceil \frac{p}{a_u} \right\rceil\right)$，左边选了 $i$ 个加上 $u$ 本身的 $1$ 个，但是还要满足面积够 $p$，所以取最大值。上界就是 $i + siz_r + 1$，也就是右面全选。

接下来我们可以用式子 $\sum_{w = ll}^{rr} (a_u - \lceil \frac{p}{w} \rceil + 1)$，也就是求出最低高度再求出剩多少个高度能满足，但是会超时。

所以我们把式子拆开变成

$$
\sum_{w = ll}^{rr} (a_u + 1) - \sum_{w = ll}^{rr} (\lceil \frac{p}{w} \rceil)
$$

发现前面可以用简单乘法解决，后面可以用前缀和解决，这道题就写完了。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+5;
int ceil(int n,int p){
	return n/p+(n%p==0 ? 0 : 1);
}
int n,p,ans=0,sum[N],tp=0,a[N],ls[N],rs[N],st[N],siz[N];
void dfs1(int u){
	siz[u]=1;
	if(ls[u]){
		dfs1(ls[u]);
		siz[u]+=siz[ls[u]];
	}
	if(rs[u]){
		dfs1(rs[u]);
		siz[u]+=siz[rs[u]];
	}
	return;
}
void dfs2(int u){
	if(!u) return;
	int l=ls[u],r=rs[u];
	if(siz[l]>siz[r]) swap(l,r);
	for(int i=0;i<=siz[l];i++){
		int L=max(i+1,ceil(p,a[u])),R=i+siz[r]+1;
		if(R>=L) ans+=(a[u]+1)*(R-L+1)-(sum[R]-sum[max(L-1,0ll)]); 
	}
	dfs2(l);
	dfs2(r);
	return;
}
signed main(){
	scanf("%lld%lld",&n,&p);
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
		sum[i]=sum[i-1]+ceil(p,i);
		if(tp==0){
			st[++tp]=i;
			continue;
		}
		int cnt=tp;
		while(cnt&&a[st[cnt]]>a[i]){
			cnt--;
		}
		if(cnt==tp){
			rs[st[cnt]]=i;
		}else{
			rs[st[cnt]]=i;
			ls[i]=st[cnt+1];
		}
		tp=cnt;
		st[++tp]=i;
	}
	dfs1(st[1]);
	dfs2(st[1]);
	printf("%lld",ans);
	return ~(-1);
}
```
