我已经在钩偶爱后两题中取得了 $49$ 分的好成绩，你也快来试试吧！

题意简述：序列边支配集 LDS 最小值。

考虑这个回应过程贪心去做只有 $2^A$ 种状态，非常的可做。

设计 $f_{i,j}$ 表示选了 $i$ 状态是 $j$ 是否可达。直接转移，预处理后时间复杂度 $O(n2^A)$。可以拿 $46$ 分。

考虑省去 $i$ 这一维，设计 $f_j$ 表示状态是 $j$ 时最大的 $i$，转移的时候发现不能直接转移。

把选数变大到包含改一下形式，每次可以选数变大，也可以包含。

1. 选数变大。直接找 $x\in j,x+1 \notin j$ 然后操作即可。
2. 包含。对于 $f_j$ 直接往后快速选支配集直到不能选，这个过程中选到的都是 $j$ 里的数。

然后考虑包含这一步的优化。找出一个东西就是 $a_x \notin j,a_{x+1} \notin j,x\ge i$ 的最小 $x$。

考虑把 $(a_x,a_{x+1})$ 变成一个二元组 $(X,Y)$，预处理 $g_{i,X,Y}$ 表示 $i$ 以后这种二元组的答案。时间复杂度 $O(nA^2+2^AA^2)$ 可以拿 $72 \sim 82$ 分。

## 技巧 $1$

我们可以通过神秘东西优化复杂度。比如说使用 Ynoi 出现过的一个技巧就是把空间分块，每隔 $B$ 个位置存一次空间，查询的时候推到存的位置再查询。

时间复杂度 $O(\dfrac{n}{B}A^2+2^A(B+A^2))$，空间 $O(\dfrac{n}{B}A^2)$。$B=50$ 时可以通过。

## 技巧 $2$

我们可以先找到第一个 $X$，然后在这个位置的基础上找 $Y$。看起来和刚才的做法没有什么区别？但是其实这样子凭空省掉了一个维度。

时间复杂度 $O(nA+2^{A-2}A^2)$ 可以通过。

```cpp
#include <bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define mkp make_pair
using namespace std;

int n,a[5000007];
int pi[57],dp[1<<21];
pii g[5000007][21];
bool ki(int msk,int y){
	if(y==-1) return 1;
	return (msk>>y)&1;
}
signed main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++) scanf("%d",&a[i]),a[i]--;
	for(int j=0;j<21;j++){
		int lst=-1;
		for(int k=0;k<21;k++) pi[k]=-1;
		for(int i=n;i>=0;i--){
			g[i][j]=mkp(lst,pi[a[i]]);
			if(i!=0&&a[i]==j) lst=i,pi[a[i-1]]=i-1;
		}
	}
	for(int j=0;j<(1<<21);j++){
		if(dp[j]==0&&j!=0) continue;
		int mx=n;
		for(int x=0;x<21;x++) if(!ki(j,x)){
			int q=g[dp[j]][x].fi;
			if(q==-1) continue;
			for(int y=0;y<21;y++) if(!ki(j,y)){
				int p=g[q][y].se;
				if(p==-1) continue;
				mx=min(mx,p-1);
			}
		}
		dp[j]=mx;
		for(int k=mx+1;k<=min(n,mx+2);k++){
			for(int i=a[k]-1;i>=-1;i--){
				if(!ki(j,i)) continue;
				dp[j^(1<<a[k])^(i>=0?1<<i:0)]=max(dp[j^(1<<a[k])^(i>=0?1<<i:0)],k);
				break;
			}
		}
	} 
	int ans=0x3f3f3f3f;
	for(int j=0;j<(1<<21);j++){
		if(dp[j]<n-1) continue;
		int ppc=0;
		for(int i=0;i<21;i++) if(ki(j,i)) ppc++;
		ans=min(ans,ppc); 
	}
	printf("%d\n",ans);
	return 0;
}
```

## 彩蛋

其实刚才 $O(na_i)$ 的部分，可以使用可持久化数组做到 $O(nf)$。其中 $f$ 是实现可持久化的复杂度。如果朴素实现是 $O(n\log n)$ 的，无法通过。

不过可持久化数组目前没有发现 $O(1)$ 做法，那就只能使用原做法了。
