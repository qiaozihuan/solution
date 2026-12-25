提前声明，没有新的思路，蒟蒻只是想要把如何想出状态设计的过程说的更加易懂。

刚做完这题，写篇题解复习一下。

注意到题目描述称这是一棵完全二叉树，证明任何一个节点只可能是以下状态：
1. 叶子
2. 一个儿子
3. 两个儿子

这个性质在后面会派上作用，先记住它。

我们看到这么一个逻辑不是特别直观的题面可以先分析一下，显然，假设我们选定一个节点作为起点，必定会按顺序进行以下操作：
1. 点亮它的子树
2. 点亮它的父亲
3. 点亮它父亲的另一个儿子为根的子树

那当我们执行完之后呢，它的父亲又将执行第二和三操作，父亲的父亲也会进行，以此类推。因此很容易设计状态为 $dp[i]$ 表示把以 $i$ 为根的子树点完所需的最小代价，但这样真的行吗？显然，这棵子树中最后一个被点亮的节点会为外面的合并产生贡献，因此还需要加一维表示最后一个点亮的节点，然后时空爆炸。于是我们要思考其他解法。

我们来思考一下当我们把一棵子树合并完之后，会进行什么操作。显然，我们要么回溯到它的某个祖先要么是这个祖先的另一个子孙节点不含这棵子树的儿子。为什么是某个祖先呢？因为可能这颗子树的某个祖先已经合并好了所有东西，只剩下这棵子树还没点亮，这种情况下只用回溯到这个祖先的父节点或者其父节点另一个儿子即可。因此，可以设计状态为 $dp[i][j][0/1]$ 表示把以 $i$ 为根的子树点完并把它的第 $j$ 个祖先/第 $j$ 个祖先的另一个儿子也给点亮共最小用多少代价。

第 $j$ 祖先表示比它层数少 $j$ 的祖先，如父节点是第 $1$ 祖先。

接下来，思考如何状态转移。首先，当 $i$ 是叶子时，点亮它不需要代价，因此很容易得到：

$$
dp[i][j][0]=dis[i][father(i,j)] \times a[father(i,j)]
$$

$$
dp[i][j][1]=(dis[i][j]+dis[brother(father(i,j-1))][1]) \times a[brother(father(i,j-1))]
$$

如果不是叶子节点，则分有 $1$ 个儿子和有 $2$ 个两种情况考虑：

若只有 $1$ 个儿子，则代表只能由这一个儿子转移过来。我们思考一下，这个转移过程中会多什么代价？显然是把 $ls(i)$ 给点亮的代价了，为什么不是 $i$ 呢？由于一点完以 $ls(i)$ 为根的子树就回溯，说明 $i$ 必须在之前点过，所以这里实际是点亮了 $ls(i)$，因此要加的是 $ls(i)$ 的代价而非 $i$ 的。对于只有一个儿子，显然：

$$
dp[i][j][0]=dp[ls(i)][j+1][0]+dis[ls(i)][1] \times a[ls(i)]
$$

$$
dp[i][j][1]=dp[ls(i)][j+1][1]+dis[ls(i)][1] \times a[ls(i)]
$$

若有 $2$ 个儿子，无疑只是枚举先走左边还是右边，逻辑和前一种方案差不多，易得：

$$
dp[i][j][0]=\min(dp[ls(i)][1][1]+dp[rs(i)][j+1][0]+dis[ls(i)][1] \times a[ls(i)],dp[rs(i)][1][1]+dp[ls(i)][j+1][0]+dis[rs(i)][1] \times a[rs(i)])
$$

$$
dp[i][j][1]=\min(dp[ls(i)][1][1]+dp[rs(i)][j+1][1]+dis[ls(i)][1] \times a[ls(i)],dp[rs(i)][1][1]+dp[ls(i)][j+1][1]+dis[rs(i)][1] \times a[rs(i)])
$$

由于每个节点只会合并一次，本质时间复杂度为 $O(n \times \log n)$。


上面的 DP 只处理了子树内部的花费，但题目要求从任意节点出发遍历整棵树。因此枚举起点 $s$，初始花费为 $dp[s][1][0]$。之后逐层向上回溯：若当前节点的兄弟存在，则加上兄弟子树的花费 $dp[bro][2][0]$ 以及走到兄弟的距离花费；若兄弟不存在，则直接加上走到父亲的花费。对所有起点取最小值即为答案。

代码如下，和刚才的口述解法有细节上的不同。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

const int maxn=200005;
const ll INF=0x3f3f3f3f3f3f3f3fLL;

int n;
ll a[maxn];
ll dis[maxn][20];
ll f[maxn][20][2];

int get_fa(int i,int j){
	if((1<<(j-1))>i)return -1;
	return i>>j;
}

int get_bro(int i,int j){
	return (i>>(j-1))^1;
}

void solve(){
	for(int i=n;i>=1;--i){
		for(int j=1;get_fa(i,j)!=-1;++j){
			f[i][j][0]=f[i][j][1]=INF;
			if((i<<1)>n){
				f[i][j][0]=dis[i][j]*a[get_fa(i,j)];
				int bro=get_bro(i,j);
				if(bro<=n){
					f[i][j][1]=(dis[i][j]+dis[bro][1])*a[bro];
				}
			}else if((i<<1|1)>n){
				int l=i<<1;
				f[i][j][0]=f[l][j+1][0]+dis[l][1]*a[l];
				f[i][j][1]=f[l][j+1][1]+dis[l][1]*a[l];
			}else{
				int l=i<<1,r=i<<1|1;
				f[i][j][0]=min(f[l][1][1]+f[r][j+1][0]+dis[l][1]*a[l],f[r][1][1]+f[l][j+1][0]+dis[r][1]*a[r]);
				f[i][j][1]=min(f[l][1][1]+f[r][j+1][1]+dis[l][1]*a[l],f[r][1][1]+f[l][j+1][1]+dis[r][1]*a[r]);
			}
		}
	}
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n;
	for(int i=1;i<=n;++i)cin>>a[i];
	dis[1][1]=0;
	for(int i=2;i<=n;++i){
		cin>>dis[i][1];
		for(int j=2;get_fa(i,j)!=-1;++j){
			dis[i][j]=dis[get_fa(i,1)][j-1]+dis[i][1];
		}
	}
	solve();
	ll ans=INF;
	for(int s=1;s<=n;++s){
		ll tmp=f[s][1][0];
		int last=s;
		for(int i=get_fa(s,1);i!=-1;i=get_fa(i,1)){
			int bro=get_bro(last,1);
			if(bro<=n){
				tmp+=dis[bro][1]*a[bro]+f[bro][2][0];
			}else{
				tmp+=dis[i][1]*a[get_fa(i,1)];
			}
			last=i;
		}
		ans=min(ans,tmp);
	}
	cout<<ans<<"\n";
	return 0;
}
```
