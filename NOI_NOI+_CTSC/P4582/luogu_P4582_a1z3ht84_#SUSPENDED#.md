### Centroid of a Tree
首先，树的的重心，具有如下性质：

> 如果重心为两个 $a,b$，那么 $a,b$ 必定是一条边上的两个端点，且把这条边断开后，以 $a,b$ 为根的子树大小相同。
>
> 如果重心只有一个 $a$，记这棵树大小为 $S$，以 $a$ 为根后其儿子最大的子树大小为 $Mx$，那么有 $S-Mx>Mx$。

简单口胡一下证明：定义**重量为以一个节点为根，其子树最大的儿子的大小**。那么重心 $a$ 就是重量最小的点。我们把 $a$ 和其子树最大的儿子 $t$ 所在的边断开，那么会形成两棵树。显然，它们大小分别为 $S-Mx$ 和 $Mx$。如果 $S-Mx=Mx$ 那么这就意味着树有两个重心；如果 $S-Mx<Mx$，那么 $t$ 的重量肯定小于$a$ ，显然 $a$ 不会成为重心，与之矛盾。

记 $dp_{x,i}$ 表示以 $x$ 为根，其所在的联通块大小为 $i$ 的方案数。

转移：
$$
dp_{x,i+j}=\sum_{t,i,j}dp_{x,i}\times dp_{t,j}
$$
复杂度 $O(n^2)$。

注意 $i,j$ 要从大到小枚举，以及 $i,j$ 的上界为节点数量就好了，不然复杂度会变成 $O(n^3)$。

对于有两个重心 $a,b$ 的情况，答案显然就是 $\sum_{i=1}^{\frac{n}{2}}dp_{a,i}\times dp_{b,i}$。

接下来考虑一个重心 $a$ 的情况。

### Part1：朴素写法
记 $tmp_{i,j}$ 表示 $a$ 所在的联通块大小为 $i$，$a$ 的重量为 $j$ 的方案数。

注意初值是 $tmp_{1,0}=1$。

转移就直接枚举 $a$ 的儿子，背包暴力合并就行了。

答案就是 $\sum_{i=1}^n \sum_{j=0}^{2j<i} tmp_{i,j}$。

这里复杂度 $O(n^3)$，足以通过本题。

这部分代码：
```cpp
namespace Sub2{
    int tmp[210][210];
    void DFS(int x,int fa){
        size[x]=1;
        dp[x][1]=1;
        for(int i=head[x];i;i=G[i].last){
            int t=G[i].ed;
            if(t==fa)continue;
            DFS(t,x);
            for(int j=size[x];j>=1;j--){
                for(int k=size[t];k>=1;k--){
                    dp[x][j+k]=(dp[x][j+k]+dp[x][j]*dp[t][k]%MOD)%MOD;
                }
            }
            size[x]+=size[t];
        }
    }
    int work(){
        DFS(Rt1,0);
        memset(tmp,0,sizeof(tmp));
        int sz=1;
        tmp[1][0]=1;
        for(int i=head[Rt1];i;i=G[i].last){
            int t=G[i].ed;
            for(int j=sz;j>=0;j--){
                for(int k=sz;k>=0;k--){
                    if(tmp[j][k]==0)continue;
                    for(int o=size[t];o>=1;o--){
                        tmp[j+o][max(k,o)]=(tmp[j+o][max(k,o)]+tmp[j][k]*dp[t][o]%MOD)%MOD;
                    }
                }
            }
            sz+=size[t];
        }
        for(int i=1;i<=n;i++){
            for(int j=0;2*j<i;j++){
                ans=(ans+tmp[i][j])%MOD;
            }
        }
        return ans;
    }
}
```
### Part2：容斥写法
换一种思路，求不合法的方案数。

对于不合法的情况，就是 $2Mx \ge S$。而 $a$ **最多只会有一个儿子** $t$，其节点数的两倍大于等于 $S$。

那么我们就直接枚举 $t$，$a$ 所在的联通块大小 $S$ 和 $t$ 的节点数 $i$。这样总复杂度是 $O(n \sum_t size_t)=O(n^2)$。

接下来就是算不合法的情况了。注意到直接拿 $dp_{a,S-i} \times dp_{t,i}$ 算是不行的，因为 $dp_{a,S-i}$ 中包含了取了 $t$ 的子树的情况。

但是，由于我们背包求的是方案数——这是满足交换律的——也就是说合并一个节点儿子的顺序不管怎么样，答案都是不会变的。因此，我们可以做一次删除的背包，也就是把 $t$ 的子树的贡献都删除掉。

这样复杂度就是完美的 $O(n^2)$。

这部分代码：
```cpp
namespace Sub2 {
	int tmp[210][210];
	void DFS(int x,int fa) {
		size[x]=1;
		dp[x][1]=1;
		for(int i=head[x]; i; i=G[i].last) {
			int t=G[i].ed;
			if(t==fa)continue;
			DFS(t,x);
			for(int j=size[x]; j>=1; j--) {
				for(int k=size[t]; k>=1; k--) {
					dp[x][j+k]=(dp[x][j+k]+dp[x][j]*dp[t][k]%MOD)%MOD;
				}
			}
			size[x]+=size[t];
		}
	}
	int work() {
		memset(tmp,0,sizeof(tmp));
		DFS(Rt1,0);
		for(int i=head[Rt1]; i; i=G[i].last) {
			int t=G[i].ed;
			for(int j=1; j<=n; j++) {
				tmp[t][j]=dp[Rt1][j];
				for(int k=1; k<=min(j,size[t]); k++)tmp[t][j]=(tmp[t][j]-tmp[t][j-k]*dp[t][k]%MOD+MOD)%MOD;
			}

		}
		for(int i=1; i<=n; i++) {
			ans=(ans+dp[Rt1][i])%MOD;
			for(int j=head[Rt1]; j; j=G[j].last) {
				int t=G[j].ed;
				for(int k=(i+1)/2; k<=min(i,size[t]); k++)ans=(ans-dp[t][k]*tmp[t][i-k]%MOD+MOD)%MOD;
			}
		}
		return ans;
	}
}
```
### AC 代码
```cpp
#include<bits/stdc++.h>
#define MOD 10007
using namespace std;
int n,T,tot,head[210],Cas,size[210],W[210],Rt1,Rt2,Weight,dp[210][210],ans;
struct node {
	int ed,last;
} G[10010];
void Add(int st,int ed) {
	tot++;
	G[tot]=node {ed,head[st]};
	head[st]=tot;
}
void GetRoot(int x,int fa) {
	size[x]=1;
	for(int i=head[x]; i; i=G[i].last) {
		int t=G[i].ed;
		if(t==fa)continue;
		GetRoot(t,x);
		size[x]+=size[t];
		W[x]=max(W[x],size[t]);
	}
	W[x]=max(W[x],n-size[x]);
	Weight=min(Weight,W[x]);
}
namespace Sub1 {
	void DFS(int x,int fa) {
		size[x]=1;
		dp[x][1]=1;
		for(int i=head[x]; i; i=G[i].last) {
			int t=G[i].ed;
			if(t==fa)continue;
			DFS(t,x);
			for(int j=size[x]; j>=1; j--) {
				for(int k=size[t]; k>=1; k--) {
					dp[x][j+k]=(dp[x][j+k]+dp[x][j]*dp[t][k]%MOD)%MOD;
				}
			}
			size[x]+=size[t];
		}
	}
	int work() {
		for(int i=1; i<=n; i++)size[i]=0;
		DFS(Rt1,Rt2);
		DFS(Rt2,Rt1);
		for(int i=1; i<=n; i++)ans=(ans+dp[Rt1][i]*dp[Rt2][i]%MOD)%MOD;
		return ans;
	}
}
namespace Sub2 {
	int tmp[210][210],sum[210][210];
	void DFS(int x,int fa) {
		size[x]=1;
		dp[x][1]=1;
		for(int i=head[x]; i; i=G[i].last) {
			int t=G[i].ed;
			if(t==fa)continue;
			DFS(t,x);
			for(int j=size[x]; j>=1; j--) {
				for(int k=size[t]; k>=1; k--) {
					dp[x][j+k]=(dp[x][j+k]+dp[x][j]*dp[t][k]%MOD)%MOD;
				}
			}
			size[x]+=size[t];
		}
	}
	int work() {
		memset(sum,0,sizeof(sum));
		memset(tmp,0,sizeof(tmp));
		DFS(Rt1,0);
		for(int i=head[Rt1]; i; i=G[i].last) {
			int t=G[i].ed;
			for(int j=1; j<=n; j++) {
				tmp[t][j]=dp[Rt1][j];
				for(int k=1; k<=min(j,size[t]); k++)tmp[t][j]=(tmp[t][j]-tmp[t][j-k]*dp[t][k]%MOD+MOD)%MOD;
			}

		}
		for(int i=1; i<=n; i++) {
			ans=(ans+dp[Rt1][i])%MOD;
			for(int j=head[Rt1]; j; j=G[j].last) {
				int t=G[j].ed;
				for(int k=(i+1)/2; k<=min(i,size[t]); k++)ans=(ans-dp[t][k]*tmp[t][i-k]%MOD+MOD)%MOD;
			}
		}
		return ans;
	}
}
int main() {
	scanf("%d",&T);
	while(T--) {
		ans=tot=0,Weight=2e9+7;
		Rt1=Rt2=-1;
		memset(head,0,sizeof(head));
		memset(W,0,sizeof(W));
		memset(dp,0,sizeof(dp));
		scanf("%d",&n);
		for(int x,y,i=1; i<=n-1; i++) {
			scanf("%d %d",&x,&y);
			Add(x,y);
			Add(y,x);
		}
		GetRoot(1,0);
		for(int i=1; i<=n; i++) {
			if(W[i]==Weight) {
				if(Rt1==-1)Rt1=i;
				else Rt2=i;
			}
		}
		if(Rt2==-1)printf("Case %d: %d\n",++Cas,Sub2::work());
		else printf("Case %d: %d\n",++Cas,Sub1::work());
	}
	return 0;
}
```
