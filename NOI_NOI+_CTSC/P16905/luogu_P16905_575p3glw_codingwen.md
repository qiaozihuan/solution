$O(n)$ 在线做法。   
目前 QOJ 最优解，洛谷次优解。   
首先一眼得出同深度的点一定连在一起。    
考虑每层的贡献。先求出深度为 $i$ 的点的 LCA，并求出每个点到 LCA 的距离 $d$，显然因为深度相同，所以 $d$ 是相同的。考虑 $K$ 和 $2d$ 的大小关系：      
- 如果 $K<2d$，那么不管从哪个点开始你都无法跨过 LCA 去遍历其他的点，因此这一层的答案为 $0$，从而整个问题的答案为 $0$。   
- 如果 $K\ge 2d$，那么你就可以以任意顺序遍历完一整层，贡献为 $cnt_i!$，其中 $cnt_i$ 表示深度为 $i$ 的点的个数。

接下来考虑跨层的贡献。       
- 如果 $K>2d$，那么你不管在哪个点结束，你都可以到达任意同深度的节点，然后向下走一步到达下一层，总步数至多为 $2d+1 \le K$ 步。   
- 如果 $K=2d$，那么你就不能跨过 LCA 去往其他子树的下一层，路径的最高点只能到 LCA 的儿子，如图：
![](https://cdn.luogu.com.cn/upload/image_hosting/dygf1361.png)
绿色路径是合法的，但红色路径是非法的。   
所以如果 LCA 的一个子树内所有深度为 $i$ 的点都没有儿子，也就是深度为 $i+1$ 的点，那么你在这个子树内既无法衔接 $i+1$，又没法跨出子树去往其它深度为 $i+1$ 的点，所以这个子树内所有深度为 $i$ 的点都是非法的，也就是不能以它们结尾。

综上所述，每层的贡献为：
- $K<2d$：贡献为 $0$。
- $K>2d$ 或这一层是最深一层：贡献为 $cnt_i!$。
- $K=2d$ 且这一层不是最深一层：记非法节点个数为 $x$，则贡献为 $(cnt_i-x)(cnt_i-1)!=\frac{cnt_i-x}{cnt_i}(cnt_i)!$。


对于单个询问，算一下每层的贡献，根据乘法原理将它们乘起来即可。   

---

这样做时间复杂度显然大于 $O(qn)$，考虑优化。   
首先你发现，记 $D=2\max d$，如果 $K<D$ 那么答案显然为 $0$，如果 $K>D$ 那么答案显然为 $\prod (cnt_i)!$。   
上面两个显然可以预处理，麻烦的是 $K=D$。   
考虑把 $K=D$ 的全部深度 $i$ 拿出来，单独计算贡献，将其计入另一个变量里，在回答询问的时候输出。   

考虑如何处理单个问题。   
求出 LCA 之后，如果直接遍历 LCA 的子树时间复杂度会高达 $O(n^2)$，不可接受。   
注意到如果 LCA 的子树内没有深度为 $i+1$ 的点，那么这棵子树的最大深度一定为 $i$，且产生的非法点贡献就是子树内最大深度点的个数。   
最大深度和最大深度点个数容易通过预处理求出，代码：
```cpp
void dfs(int x,int ffa){
	fa[x]=ffa;//父亲
	mxdep[x]=dep[x]=dep[ffa]+1;//最大深度
	mxc[x]=1;//最大深度点个数
	cd[dep[x]]++;//cnt_i
	for(int y:vec[x]){
		if(y==ffa)continue;
		dfs(y,x);
    //更新 mxdep 和 mxc
		if(mxdep[y]>mxdep[x]){
			mxdep[x]=mxdep[y];
			mxc[x]=mxc[y];
		}else if(mxdep[y]==mxdep[x])mxc[x]+=mxc[y];
	}
}
...
// mx 表示 D
int res=1,ans;// res 表示 K>D 时的答案，ans 表示 K=D 时的答案
for(int i=1;i<=mxdep[1];i++)res=1ll*res*jc[cd[i]]%mod;
ans=res;
for(int i=1;i<mxdep[1];i++){
  if(dpn[i]!=mx)continue;
  int x=dpl[i],cnt=cd[i],ill=0;//x 表示 lca，cnt 表示深度为 i 的个数，ill 表示非法点个数
  for(int y:vec[x]){
    if(y==fa[x])continue;
    if(mxdep[y]==i)ill+=mxc[y];
  }
  ans=1ll*ans*(cnt-ill)%mod*inv[cnt]%mod;//相对 res 会乘上 (cnt-ill)/cnt 的贡献
}
//查询时判断 K 和 D 的大小关系并输出 0,ans,res 即可。
```

可以证明这一部分的时间复杂度为 $O(n)$。
:::info[证明]{open}
因为 $D$ 都相同，所以需要计算的 $i$ 的 LCA 深度不同，所以点一定不同。而遍历所有点出度的复杂度为 $O(n)$，所以这一部分的时间复杂度一定小于 $O(n)$。
:::

---

现在代码的时间复杂度变成了 $O(n \log n)$，瓶颈为计算所有深度为 $i$ 的点的 LCA，考虑优化瓶颈。   
考虑 $1$ 会成为哪些深度的 LCA。   
求出所有子树的子树最大深度（`mxdep`），设次大子树深度为 $x_2$，最大子树深度为 $x_1$。   
- 对于深度为 $1\sim x_2$ 的点，因为它们会集中于 $1$ 的至少两棵子树，所以它们的 LCA 为 $1$。
- 对于深度 $> x_2$ 的点，它们只集中于 $1$ 的一颗子树中，所以 LCA 为 $1$ 的子孙节点，且一定集中于最深的那棵子树，递归进最深子树执行类似子问题即可。

注意特判 $x_1$ 和 $x_2$ 不存在的情况。   
代码：
```cpp
void dfs2(int x,int ffa,int dp){//当前位于节点 x，dp->n 的 LCA 尚未确定，易证 dp>=dep_x
	if(dp>mxdep[1])return ;
	int mx=-1,mxid=-1,mx2=-1;
	for(int y:vec[x]){
		if(y==ffa)continue;
		if(mxdep[y]>=mx){
			mx2=mx;
			mx=mxdep[y];
			mxid=y;
		}else if(mxdep[y]>=mx2)mx2=mxdep[y];
	}//求 x1,x2 以及最深子树的编号
	if(mx==-1){// 不存在子节点
		dpl[dp]=x;//dpl[i] 表示深度为 i 的点的 LCA
		return ;
	}
	if(mx2==-1){//只有一个儿子
		if(dp==dep[x]){//如果 dep[x] 尚未确定，那么 dpl[dep[x]] 一定为 x。
			dpl[dp]=x;
			dfs2(mxid,x,dp+1);
		}else dfs2(mxid,x,dp);
		return ;
	}
	for(int i=dp;i<=mx2;i++)dpl[i]=x;//赋值
	dfs2(mxid,x,max(dp,mx2+1));//递归子问题
}
...
dfs2(1,0,1)
```

易证这个方法时间复杂度均摊 $O(n)$。   

---

综上所述，我们在 $O(n)$ 的时间内在线解决了这个问题。   
:::success[AC 代码（非最优解）]
温馨提示：我添加了防抄袭的代码，喜欢 copy 的小朋友们请慎重选择哦~

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=998244353,N=5e5+10;
int jc[N],fa[N],inv[N],cd[N],dep[N],dpl[N],dpn[N],mxdep[N],mxc[N];
vector<int> vec[N];
void dfs(int x,int ffa){
	fa[x]=ffa;
	mxdep[x]=dep[x]=dep[ffa]+1;
	mxc[x]=1;
	cd[dep[x]]++;
	for(int y:vec[x]){
		if(y==ffa)continue;
		dfs(y,x);
		if(mxdep[y]>mxdep[x]){
			mxdep[x]=mxdep[y];
			mxc[x]=mxc[y];
		}else if(mxdep[y]==mxdep[x])mxc[x]+=mxc[y];
	}
}
void dfs2(int x,int ffa,int dp){
	if(dp>mxdep[1])return ;
	int mx=-1,mxid=-1,mx2=-1;
	for(int y:vec[x]){
		if(y==ffa)continue;
		if(mxdep[y]>=mx){
			mx2=mx;
			mx=mxdep[y];
			mxid=y;
		}else if(mxdep[y]>=mx2)mx2=mxdep[y];
	}
	if(mx==-1){
		dpl[dp]=x;
		return ;
	}
	if(mx2==-1){
		if(dp==dep[x]){
			dpl[dp]=x;
			dfs2(mxid,x,dp+1);
		}else dfs2(mxid,x,dp);
		return ;
	}
	for(int i=dp;i<=mx2;i++)dpl[i]=x;
	dfs2(mxid,x,max(dp,mx2+1));
}
void solve(){
	int n,q;
	scanf("%d%d",&n,&q);
	for(int i=1;i<n;i++){
		int x,y;
		scanf("%d%d",&x,&y);
		vec[x].push_back(y);
		vec[y].push_back(x);
	}
	dfs(1,0);
	dfs2(1,0,1);
	int mx=0;
	for(int i=1;i<=mxdep[1];i++){
		dpn[i]=2*(i-dep[dpl[i]]);
		mx=max(mx,dpn[i]);
	}
	int res=1,ans;
	for(int i=1;i<=mxdep[1];i++)res=1ll*res*jc[cd[i]]%mod;
	ans=res;
	for(int i=1;i<mxdep[1];i++){
		if(dpn[i]!=mx)continue;
		int x=dpl[i],cnt=cd[i],ill=0;
		for(int y:vec[x]){
			if(y==fa[x])continue;
			if(mxdep[y]==i)ill+=mxc[y];
		}
		ans=1ll*ans*(cnt-ill)%mod*inv[cnt]%mod;
	}
	while(q--){
		int k;
		scanf("%d",&k);
		if(k<mx)printf("0 ");
		else if(k==mx)printf("%d ",ans);
		else printf("%d ",res);
	}
	printf("\n");
    for(int i=1;i<=n;i++){
		vec[i].clear();
		cd[i]=0;
	}
}
int main(){
	jc[0]=inv[1]=1;
	for(int i=1;i<=1e5;i++)jc[i]=1ll*jc[i-1]*i%mod;
	for(int i=2;i<=1e5;i++)inv[i]=(-1ll*(mod/i)*inv[mod%i]%mod+mod)%mod;
	int T;
	scanf("%d",&T);
	while(T--)solve();
	return 0;
}
```
:::
