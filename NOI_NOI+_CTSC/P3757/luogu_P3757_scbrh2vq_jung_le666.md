考场切了。喜提最劣解。

:::info[花絮]
> 很遗憾，您的《题解：P3757 \[CQOI2017] 老 C 的键盘》不符合推荐标准。原因是：【中文】与【英文、数字或公式】之间应以半角空格隔开。

可我并不认为“隔壁”和“P2026”是相邻的。

> 很遗憾，您的《题解：P3757 \[CQOI2017] 老 C 的键盘》不符合推荐标准。原因是：【中文】与【英文、数字或公式】之间应以半角空格隔开。笑点解析：老 C 的键盘。

你说得对，但是标题里是这样写的。  
太草了。
:::

## 思路

我们很快联想到隔壁 [P2026](https://www.luogu.com.cn/problem/P2606)，于是以光速将其变成满二叉树。\
~~然后我们用 $5$ 秒思考一下。~~

### 1s

我们发现这个东西很有转移性质，考虑 dp。$dp_{i,j}$ 表示第 $i$ 个节点高度为 $j$。

### 2s

我们发现这个 dp 是错的。题目要求每个键高度互不相同。这个 dp 维护不来这东西。容斥也很困难。

### 3s

考虑换 dp，需要让他可以维护高度互不相同时元素的大小。

### 4s

令 $dp_{i,j}$ 表示在以 $i$ 为根的子树内，节点 $i$ 高度的排名为 $j$ 的方案数。

### 5s

这个很对啊。考虑如何转移。只考虑左右都有子树的情况。\
对于节点 $u$，定义 $f_{i,j}$ 为将 $u$ 子树中除 $u$ 的节点按照高度排序，左儿子排名为 $i$，右儿子排名为 $j$ 的方案数。然后枚举 $u$ 在其中的排名即可。

## 时间复杂度

打着打着你发现不对有问题。

```cpp
//最后会给出完整代码，这里只给部分
void dfs(ll x){
  //...
	for(int i=1;i<=siz[x]-1;i++){
		for(int j=1;j<=siz[x]-1;j++){
			temp[i][j]=0;
		}
	}
	for(int i=1;i<=siz[x]-1;i++){
		for(int j=i+1;j<=siz[x]-1;j++){
			for(int a=0;a<=i-1;a++){
				for(int b=0;b<=j-1-i;b++){
					//...
				}
			}
		}
	}
	//...
}
```

时间复杂度疑似 $O(n^5)$，怎么办？\
交了，发现过了，说明复杂度可能算错了。~~不排除常数小的可能性。~~\
发现时间复杂度其实是 $O(n^4)$ 的。

:::info[分析]
这里只考虑满二叉树，设有 $n$ 个节点，那么会有 $\log_2(n+1)$ 层。\
那么对于这棵树的第 $i$ 层（根节点所在层设为第 $0$ 层），每一层的每个节点子树大小为 $2^{\log_2(n+1)-i}$，总共 $2^i$ 个节点。\
那么，对于第 $i$ 层节点，单个节点的时间复杂度为 $O((2^{\log_2(n+1)-i})^4)$。
总时间复杂度为：

$$
O(\sum_{i=0}^{\log_2(n+1)-1}2^i(2^{\log_2(n+1)-i})^4)\\
=O(\sum_{i=0}^{\log_2(n+1)-1}(n^4\frac{1}{2^{3i}}))\\
=O(n^4\sum_{i=0}^{\log_2(n+1)-1}{(\frac{1}{8})^i})\\
=O(n^4\frac{1-(\frac{1}{8})^{\log(n+1)}}{\frac{7}{8}})\\
=O(n^4-n)\\
=O(n^4)
$$

证错了锤死我。
:::

所以随便跑。

## code

:::info[石山代码]
```cpp line-numbers
#include<bits/stdc++.h>
#define ll long long
#define db long double
#define mod 1000000007
#define pii pair<ll,ll>
using namespace std;

ll max(ll a,ll b){return (a>b?a:b);}
ll min(ll a,ll b){return (a<b?a:b);}
ll ksm(ll a,ll d){
	if(d==1)return a;
	if(d==0)return 1;
	return ksm(a*a%mod,d/2)*(d%2==1?a:1)%mod;
}
ll n,ans,dp[105][105],temp[105][105],siz[105],jc[105],ny[105];
char opt[105]; 

void dfs(ll x){
	if(2*x>n){
		dp[x][1]=1;
		siz[x]=1;
		return;
	}
	if(2*x<=n && 2*x+1>n){
		dp[x][(opt[2*x]=='>')+1]=1;
		siz[x]=2;
		return;
	}
	dfs(2*x);dfs(2*x+1);
	siz[x]=1+siz[2*x]+siz[2*x+1];
	
	for(int i=1;i<=siz[x]-1;i++){
		for(int j=1;j<=siz[x]-1;j++){
			temp[i][j]=0;
		}
	}
	for(int i=1;i<=siz[x]-1;i++){
		for(int j=i+1;j<=siz[x]-1;j++){
			temp[i][j]=0;
			for(int a=0;a<=i-1;a++){
				for(int b=0;b<=j-1-i;b++){
					if(a+b+1<=siz[2*x])
					temp[i][j]=(temp[i][j]+jc[i-1]*ny[a]%mod*ny[i-1-a]%mod*jc[j-i-1]%mod*ny[b]%mod*ny[j-i-1-b]%mod*jc[siz[x]-j-1]%mod*ny[siz[2*x]-a-b-1]%mod*ny[siz[x]-j-siz[2*x]+a+b]%mod*dp[2*x][a+1]%mod*dp[2*x+1][j-a-b-1]%mod)%mod;
				}
			}
		}
	}
	
	for(int i=1;i<=siz[x]-1;i++){
		for(int j=i+1;j<=siz[x]-1;j++){
			temp[j][i]=0;
			for(int a=0;a<=i-1;a++){
				for(int b=0;b<=j-1-i;b++){
					if(a+b+1<=siz[2*x+1])
					temp[j][i]=(temp[j][i]+jc[i-1]*ny[a]%mod*ny[i-1-a]%mod*jc[j-i-1]%mod*ny[b]%mod*ny[j-i-1-b]%mod*jc[siz[x]-j-1]%mod*ny[siz[2*x+1]-a-b-1]%mod*ny[siz[x]-j-siz[2*x+1]+a+b]%mod*dp[2*x+1][a+1]%mod*dp[2*x][j-a-b-1]%mod)%mod;
				}
			}
		}
	}
	for(int i=1;i<=siz[x];i++){
		if(opt[2*x]=='>'&&opt[2*x+1]=='<'){
			for(int a=1;a<=i-1;a++){
				for(int b=i;b<=siz[x]-1;b++){
					dp[x][i]=(dp[x][i]+temp[a][b])%mod;
				}
			}
		}else if(opt[2*x]=='>'&&opt[2*x+1]=='>'){
			for(int a=1;a<=i-1;a++){
				for(int b=1;b<=i-1;b++){
					dp[x][i]=(dp[x][i]+temp[a][b])%mod;
				}
			}
		}else if(opt[2*x]=='<'&&opt[2*x+1]=='<'){
			for(int a=i;a<=siz[x]-1;a++){
				for(int b=i;b<=siz[x]-1;b++){
					dp[x][i]=(dp[x][i]+temp[a][b])%mod;
				}
			}
		}else if(opt[2*x]=='<'&&opt[2*x+1]=='>'){
			for(int a=i;a<=siz[x]-1;a++){
				for(int b=1;b<=i-1;b++){
					dp[x][i]=(dp[x][i]+temp[a][b])%mod;
				}
			}
		}
	}
	for(int i=1;i<=siz[x]-1;i++){
		for(int j=1;j<=siz[x]-1;j++){
			temp[i][j]=0;
		}
	}
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=2;i<=n;i++){
		cin>>opt[i];
	}
	jc[0]=1;
	for(int i=1;i<=100;i++){
		jc[i]=jc[i-1]*i%mod;
	}
	ny[100]=ksm(jc[100],mod-2);
	for(int i=100;i>=1;i--){
		ny[i-1]=ny[i]*i%mod;
	}
	dfs(1);
	for(int i=1;i<=n;i++){
		ans=(ans+dp[1][i])%mod;
	}
	cout<<ans<<'\n';
	return 0;
}
```
:::
