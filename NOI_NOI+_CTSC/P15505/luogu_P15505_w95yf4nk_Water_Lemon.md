[题目](https://www.luogu.com.cn/problem/P15505)

模拟赛偶遇，鏖战 2h 无法战胜。

## 0x01 思路

我们先断环为链，对于一个赛道，我们会将一段区间分为两部分。这启示我们进行区间 dp。

设 $f_{l,r,0/1}$ 表示考虑 $[l,r]$ 这个区间，从 $l$ 出发与从 $r$ 出发的最大赛道数，不难得到转移：

$$f_{l,r,0}=\max(f_{l+1,v,1},f_{v,r,0})+1$$
$$f_{l,r,1}=\max(f_{l,v,1},f_{v,r-1,0})+1$$

其中 $v$ 为出发点能到达且落在 $[l,r]$ 内的点。答案就为 $\max f_{i,i+n-1,0/1}$。可以得到 $k=0$ 的部分分。

对于 $k=1$ 我们可以得出它与 $k=0$ 部分的关系。

首先 $k=1$ 包含 $k=0$ 所以我们强制边的重叠，最后对 $k=0$ 取 max。

![](https://cdn.luogu.com.cn/upload/image_hosting/y4zbuy93.webp)

从起点开始，先走一条红边，再圆的一侧按时针方向走，再通过蓝边跳入圆的另一侧，最后在两侧选择一侧进行 $k=0$ 的走法。

注意到我们只关心起点，绿段的起点与终点，跳跃点四个点，枚举可以做到 $O(n^4)$ 时间复杂度，不够优秀。

这四个点中，只有起点作用最小，而且我们发现它其实不必枚举。起点的作用只有“给橙框里的走法让路”与“+1 贡献”两个。对于橙框而言，范围自然越大越好，所以我们完全可以贪心取最靠近绿段的，指向绿段的起点的点。复杂度 $O(n^3)$。

## 0x02 代码

代码的讨论很多，很恶心，需要仔细研究。

:::success[代码]
```cpp
#include<bits/stdc++.h>
typedef long long Int;
typedef unsigned long long ull;
using namespace std;
#define endl '\n'
const int N=1010;
int n,k;
vector<int > edge[N],_edge[N];
int f[N][N][2],pre[N][N],suf[N][N];
void init(){
	for(int i=1;i<=2*n;i++) sort(edge[i].begin(),edge[i].end()),sort(_edge[i].begin(),_edge[i].end());
	for(int len=2;len<=n;len++){//计算 f
		for(int l=1,r=len;r<=2*n;l++,r++){
			for(int v:edge[l]) if(l<=v&&v<=r) f[l][r][0]=max({f[l][r][0],f[l+1][v][1]+1,f[v][r][0]+1});
			for(int v:edge[r]) if(l<=v&&v<=r) f[l][r][1]=max({f[l][r][1],f[l][v][1]+1,f[v][r-1][0]+1});
		}
	}
    //计算绿段贡献
	for(int i=1;i<=2*n;i++) for(int j=1;j<=2*n;j++) pre[i][j]=suf[i][j]=-1e9;
	for(int i=1;i<=2*n;i++) pre[i][i]=suf[i][i]=0;
	for(int l=1;l<=2*n;l++){
		for(int r=l+1;r<=min(2*n,l+n-1);r++){
			for(int v:_edge[r]){
				if(v>=l&&v<r) pre[l][r]=max(pre[l][r],pre[l][v]+1);
			}
		}
	}
	for(int r=1;r<=2*n;r++){
		for(int l=r-1;l>=max(1,r-n+1);l--){
			for(int v:_edge[l]){
				if(v>l&&v<=r) suf[l][r]=max(suf[l][r],suf[v][r]+1);
			}
		}
	}
}
pair<int ,int > sol1(){//对k=0的答案进行计算
	int ans=0,st=1;
	for(int i=1;i<=n;i++){
		if(f[i][i+n-1][0]>ans) ans=f[i][i+n-1][0],st=i;
		if(f[i][i+n-1][1]>ans) ans=f[i][i+n-1][1],st=i+n-1;
	}
	return {ans,(st-1)%n+1};
}
pair<int ,int > sol2(){//对k=1的答案进行计算
	int ans=0,st=1;
	for(int l=1;l<=n;l++){//绿段按点从小到大走
		for(int r=l+1;r<l+n;r++){
			if(pre[l][r]<=0) continue;
			int s=0;//贪心取起点
			for(int d:_edge[l]) if(d>r&&d<l+n){s=d;break;}
			if(!s) continue;
			int ds=pre[l][r]+2;
			for(int v:edge[r]){
				if(v<=s) continue;
				if(v>=l+n) break;
				int add=max(f[s+1][v][1],f[v][l+n-1][0]);
				if(ds+add>ans) ans=ds+add,st=s;
			}
		}
	}
	for(int l=n+1;l<=2*n;l++){//绿段按点从大到小走
		for(int r=l-n+1;r<l;r++){
			if(suf[r][l]<=0) continue;
			int s=0;
			for(int d:_edge[l]){if(d<=l-n) continue;if(d<r) s=d;else break;}
			if(!s) continue;
			int ds=suf[r][l]+2;
			for(int v:edge[r]){
				if(v<=l-n) continue;
				if(v>=s) break;
				int add=max(f[v][s-1][0],f[l-n+1][v][1]);
				if(ds+add>ans) ans=ds+add,st=s;
			}
		}
	}
	return {ans,(st-1)%n+1};
}
signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>k;
	for(int i=1,x;i<=n;i++){
		while(cin>>x&&x){
			edge[i].emplace_back(x);edge[i].emplace_back(x+n);
			edge[i+n].emplace_back(x);edge[i+n].emplace_back(x+n);
			_edge[x].emplace_back(i);_edge[x].emplace_back(i+n);
			_edge[x+n].emplace_back(i);_edge[x+n].emplace_back(i+n);
		}
	}
	init();
	if(!k){
		pair<int ,int > ans=sol1();
		cout<<ans.first<<endl<<ans.second<<endl;
	}
	else{
		pair<int ,int > ans=max(sol1(),sol2());
		cout<<ans.first<<endl<<ans.second<<endl;
	}
	return 0;
}
```
:::
