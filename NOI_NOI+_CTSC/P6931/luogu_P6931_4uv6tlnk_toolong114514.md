## 解题思路
偷完东西后三视图不变的条件如下：

- 没有箱子的位置一定要留空，有箱子的位置不能留空。
- 每行/列最高箱子的高度和原来相同（位置可能不同）。

那么有一个直观的做法：先把有箱子的位置拿到只剩一个箱子，然后再放回去补齐每行每列的最高箱子堆（只补一个），剩下的箱子数即为答案。

但这样做是有问题的。

补完箱子后，可能有一行和一列的最高箱子堆的位置是一样的，会算重。

只需要加回重复部分即可。

我们原来算出来的箱子数是固定的，那么要最大化重复的箱子堆。

同时还注意到，箱子堆最多只会被一组行/列共享。

此时转化成了一个二分图最大匹配问题。

左部点是行编号，右部点是列编号，枚举共享位置（原来有箱子）判断对用行列最大值是否相同并连边，跑匈牙利即可。

时间复杂度 $O(n^2m)$，可以通过本题。
## 参考代码
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=105;
struct node{int to,nxt;}edge[N*N];
int head[N];
int cnt;
void add(int u,int v){
	edge[++cnt]={v,head[u]};
	head[u]=cnt;
}
bool vst[N];
int match[N];
bool dfs(int x){
	for(int i=head[x];i!=-1;i=edge[i].nxt){
		if(!vst[edge[i].to]){
			vst[edge[i].to]=1;
			if(!match[edge[i].to]||dfs(match[edge[i].to])){
				match[edge[i].to]=x;
				return 1;
			}
		}
	}
	return 0;
}
int rmax[N],cmax[N];//rmax:一行的最大值 cmax:一列的最大值 
int a[N][N];
int n,m;
ll ans;
signed main(){
	memset(head,-1,sizeof(head));
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>a[i][j];
			if(a[i][j]) ans+=a[i][j]-1;
			cmax[j]=max(cmax[j],a[i][j]);
			rmax[i]=max(rmax[i],a[i][j]);
		}
	}
	for(int i=1;i<=n;i++) if(rmax[i]) ans-=rmax[i]-1;
	for(int i=1;i<=m;i++) if(cmax[i]) ans-=cmax[i]-1;
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) if(cmax[j]==rmax[i]&&a[i][j]) add(i,j);
	for(int i=1;i<=n;i++){
		memset(vst,0,sizeof(vst));
		if(dfs(i)&&rmax[i]) ans+=rmax[i]-1;
	}
	cout<<ans;
	return 0;
}
```
[AC record](https://www.luogu.com.cn/record/247142839)

Written by [toolong114514](/user/477821) on 2025/11/14.
