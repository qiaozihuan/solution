首先非常明显是区间 dp 的题目。

这个区间不可以拆分合并，那么我们就只能考虑枚举左端点还是右端点出去。

题目给出的条件我们可以用栈模拟来完成消除。

但是在 dp 状态里面我们不可能记录一个栈内的信息。

那么我们不妨考虑两种不同的情况，从而实现两种不同的转移。

第一种就是将这个球直接放进杯子内，在整个过程中都不被消去。

由于这一定会使答案增大，不需要考虑正确性的问题，直接进行转移即可。

第二种则是这个球和另外一个球消除了。

这时我们需要保证其正确性，因为这个会使答案更优。

假设我们目前需要将区间 $[l,r]$ 内的球装进杯子，此时我们选择 $l$ 作为第一个拿出来的球，与 $l$ 消除的球为 $k$，看看整个进行的过程。

首先 $l$ 会被拿出来，之后会把 $l$ 后面的一些小球以及 $[k+1,r]$ 中的小球全部合并，最后再把 $k$ 拿出来，与 $l$ 消除。

但是如果要进行这个转移，那么我们还需要枚举在 $l$ 的后面要拿出来多少小球，能否与 $[k+1,r]$ 中的球全部消掉，消掉的话最多需要占用多少空间。

为了得到最优答案，我们明显要枚举取在 $l$ 之后的多少小球，此时的时间复杂度还保持在 $O(n^4)$，可以接受。

然而难点在于如何判断中间的小球能否合并，又最多需要占用多少空间。

明显我们可能需要在进行一个 dp 来完成，由于要合并两个区间，我们用 $f_{l1,r1,l2,r2}$ 表示合并 $[l1,r1]$ 和 $[l2,r2]$ 所需要的最小的最大空间大小。

这一部分和我们上一个 dp 的思路差不多，都是合并左右两个点，但是由于这个状态要求全部用完，所以转移会更加方便，只需要枚举左右两个端点匹配的球，用这个球将一个区间分成三部分，再去枚举另外一个区间，把另外一个区间也分成三个部分，进行转移即可。

但是这样时间复杂度为 $O(n^6)$ 的，但是我们可以使用异或哈希来判断是否有可能全部消除，并且本身就有很多状态不会被使用到，因此不用做处理，这样就能直接过了。

代码：

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
using namespace std;
int n,a[55],h[55],pre[55],f[55][55][55][55];
bool vis2[55][55][55][55],vis[55][55];
pair<int,int> dp[55][55];
int dfs2(int l1,int r1,int l2,int r2){
	if(l1>r1&&l2>r2)return 0;
	if((r1-l1+r2-l2&1)||pre[r2]^pre[l2-1]^pre[r1]^pre[l1-1])return 1e9;
	if(l1>r1)l1=1,r1=0;
	if(l2>r2)l2=1,r2=0;
	if(vis2[l1][r1][l2][r2])return f[l1][r1][l2][r2];
	vis2[l1][r1][l2][r2]=1;
	int &res=f[l1][r1][l2][r2];
	res=1e9;
	for(int i=l1;i<=r1;i++){
		if(i!=l1&&a[i]==a[l1])for(int j=l2-1;j<=r2;j++)res=min(res,max({2,dfs2(l1+1,i-1,j+1,r2)+1,dfs2(i+1,r1,l2,j)}));
		if(i<r2&&a[i]==a[r2])for(int j=l2-1;j<r2;j++)res=min(res,max({2,dfs2(l1,i-1,j+1,r2-1)+1,dfs2(i+1,r1,l2,j)}));
	}
	for(int i=l2;i<=r2;i++){
		if(i!=r2&&a[i]==a[r2])for(int j=l1;j<=r1+1;j++)res=min(res,max({2,dfs2(l1,j-1,i+1,r2-1)+1,dfs2(j,r1,l2,i-1)}));
		if(l1<=r1&&a[i]==a[l1])for(int j=l1+1;j<=r1+1;j++)res=min(res,max({2,dfs2(l1+1,j-1,i+1,r2)+1,dfs2(j,r1,l2,i-1)}));
	}
	return res;
}
pair<int,int> dfs(int l,int r){
	if(l>r)return {0,0};
	if(vis[l][r])return dp[l][r];
	vis[l][r]=1;
	pair<int,int> &res=dp[l][r];
	res={1e9,1e9};
	pair<int,int> tmp=dfs(l+1,r);
	res=min(res,{tmp.fi+1,tmp.se+1});
	tmp=dfs(l,r-1);
	res=min(res,{tmp.fi+1,tmp.se+1});
	for(int i=l;i<=r;i++){
		if(i!=l&&a[i]==a[l]){
			for(int j=l+1;j<=i;j++){
				int w=dfs2(l+1,j-1,i+1,r);
				if(w>=1e9)continue;
				tmp=dfs(j,i-1);
				res=min(res,{tmp.fi,max({2,tmp.se,w+1})});
			}
			for(int j=i+1;j<=r;j++){
				int w=dfs2(l+1,i-1,j+1,r);
				if(w>=1e9)continue;
				tmp=dfs(i+1,j);
				res=min(res,{tmp.fi,max({2,tmp.se,w+1})});
			}
		}
		if(i!=r&&a[i]==a[r]){
			for(int j=l;j<=i;j++){
				int w=dfs2(l,j-1,i+1,r-1);
				if(w>=1e9)continue;
				tmp=dfs(j,i-1);
				res=min(res,{tmp.fi,max({2,tmp.se,w+1})});
			}
			for(int j=i+1;j<r;j++){
				int w=dfs2(l,i-1,j+1,r-1);
				if(w>=1e9)continue;
				tmp=dfs(i+1,j);
				res=min(res,{tmp.fi,max({2,tmp.se,w+1})});
			}
		}
	}
	return res;
}
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=n;i++)h[i]=rand();
	for(int i=1;i<=n;i++)pre[i]=pre[i-1]^h[a[i]];
	cout<<dfs(1,n).fi<<' '<<dfs(1,n).se;
	return 0;
}

``````
