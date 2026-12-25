# [题目传送门](https://www.luogu.com.cn/problem/P6213)

# 想法
第一眼应该就是树形 DP 了。然后想一下方程。

首先从 $d$ 点开始 DP 应该是没有问题的。

因为一定要经过 $d$ 点，所以在 DP 时强制加入 $fa$ 的贡献。这样就满足要求了。

## 方程
再思考一下，发现第一次扫描是将 $son$ 中挑最优的走。

$$val_{fa}=\sum^{k_{fa}} val_{son}$$

换根时加入 $fa$ 的贡献就好了。
此时要讨论 $val_{fa}$ 的改变。

$mx$ 为没被选的最大值，$mn$ 为被选的最小值。

如果 $fa$ 选了满了。
这个用 $mx$ 判断。

$$val_{fa}=val_{fa}-val_{son}-w_i$$

如果没有且选了 $son$。

$$val_{fa}=val_{fa}-val_{son}-w_i+mx_{fa}$$



如果 $son$ 选满了。

$$val_{son}=val_{son}-mn_{son}+val_{fa}$$

如果 $son$ 没选满

$$val_{son}=val_{son}+val_{fa}$$

```cpp
//mx为没被选的最大值 mn为被选的最小值
//d 为题面的 k
void dfs2(int x,int fa){
	int tmp=val[x];
	for(int i=fst[x];i;i=nxt[i]){
		int to=e[i];
		if(to==fa) continue;
		if(d[to]==1) continue;
		val[x]=tmp;
		if(d[x]>=sz[x]){
			val[x]=tmp-val[to]-w[i];
			//son全选了
		}
		else {	
			if(val[to]+w[i]>mx[x]&&d[x]>1) {
				val[x]=tmp-val[to]-w[i]+mx[x];
				//to被选了 去掉
			}
		}
		if(d[to]>sz[to]){
			val[to]=val[to]+val[x]+w[i];
		}
		else {
			val[to]=val[to]-mn[to]+val[x]+w[i];
			mx[to]=mn[to];
		}
		//换根
		ans=max(ans,val[to]);
		sz[to]++;
		dfs2(to,x);
		sz[to]--;
	}
}
```
## 总结
换根 DP 应该是不难的，但这道题细节很多，我 $val$ 忘回溯挂了好久。

其他的就比较像模板了，但是判断是否被选的那一部分比较不一样。而且 $sz$ 也要更新。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e6+5;
int mx[maxn],mn[maxn];
int fst[maxn<<1],e[maxn<<1],nxt[maxn<<1],cnt,w[maxn<<1];
priority_queue<int> q[maxn],chk;
int val[maxn],sz[maxn],d[maxn];
int ans=0;
void add(int x,int y,int val){
	nxt[++cnt]=fst[x];
	fst[x]=cnt;
	e[cnt]=y;
	w[cnt]=val;
}
void dfs(int x,int fa){
	sz[x]=1;
	for(int i=fst[x];i;i=nxt[i]){
		int to=e[i];
		if(to==fa) continue;
		sz[x]++;
		dfs(to,x);
		q[x].push(val[to]+w[i]);
	}
	for(int i=1;i<d[x]&&q[x].size();i++){
		val[x]+=q[x].top(); 
		mn[x]=q[x].top();
		q[x].pop();
	}
	if(q[x].size()) {
		mx[x]=q[x].top();
	}
}
void dfs2(int x,int fa){
	int tmp=val[x];
	for(int i=fst[x];i;i=nxt[i]){
		int to=e[i];
		if(to==fa) continue;
		if(d[to]==1) continue;
		val[x]=tmp;
		if(d[x]>=sz[x]){
			val[x]=tmp-val[to]-w[i];
		}
		else {	
			if(val[to]+w[i]>mx[x]&&d[x]>1) {
				val[x]=tmp-val[to]-w[i]+mx[x];
			}
		}
		if(d[to]>sz[to]){
			val[to]=val[to]+val[x]+w[i];
		}
		else {
			val[to]=val[to]-mn[to]+val[x]+w[i];
			mx[to]=mn[to];
		}
		ans=max(ans,val[to]);
		sz[to]++;
		dfs2(to,x);
		sz[to]--;
	}
}
int n,D;
signed main(){
	scanf("%d%d",&n,&D);
	for(int i=1;i<n;i++){
		int x,y,z;
		scanf("%d%d%d",&x,&y,&z);
		add(x,y,z);
		add(y,x,z);
	}
	for(int i=1;i<=n;i++){
		scanf("%d",&d[i]);
	}
	dfs(D,0);
	ans=val[D];
	dfs2(D,0);
	printf("%d\n",ans);
	return 0;
}
```
