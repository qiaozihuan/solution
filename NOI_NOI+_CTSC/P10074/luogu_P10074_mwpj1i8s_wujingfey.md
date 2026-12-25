## 一篇不用斜率优化 DP 的题解

[传送门](https://www.luogu.com.cn/problem/P10074)

题意描述有点复杂，略过了。

## 题解
说在前面：~~这是一篇充分发挥人类智慧的题解~~。关于正确性：还没严谨证明，但通过了本题且和 std 对拍了一下午，没拍出问题。

首先把怪物的血量**从高到低**排序，画在坐标系上如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/rgsmc96a.png)

如果我们的玩家是个莽夫，怼着一个怪打直到打死它，根据题意玩家是个倒霉蛋只会打血最后的 $m$ 只怪物，所以我们的花费如图（黑色部分）：
![](https://cdn.luogu.com.cn/upload/image_hosting/zm1h09pw.png)

但显然我们的玩家很聪明，会用别的方案打怪兽。比如我们可以选择一个 $x$，选择怪兽打 $x$ 次，如果没打死就换另一只。花费如图（黑色部分）：

![](https://cdn.luogu.com.cn/upload/image_hosting/r6wb38b5.png)

那么现在有一种~~人类智慧~~的杀怪方法：

1. 先选择一个比较小的 $x_1$，对每个怪物干 $x$ 刀，杀死血量较少的若干只怪物。
![](https://cdn.luogu.com.cn/upload/image_hosting/d6o1u956.png)
2. 在剩下的怪物中，我们选择另外一个 $x_2$，对活着的怪物打 $x_2$ 刀，直到杀满 $m$ 只怪物。

![](https://cdn.luogu.com.cn/upload/image_hosting/osquan8r.png)

先枚举 $x_1$ 杀死的怪物数，然后对每种情况，继续枚举 $x_2$，据剩下的怪物数量计算答案。在枚举 $x_2$ 的时候用前缀和优化可以把复杂度优化到 $O(nm)$。

## CODE:
```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2005,INF=1e18+7;
int T,a[N],b[N],sum[N],n,m,ans=INF;
bool cmp(int a,int b){
	return a>b;
}
int solve(int N,int M){//在前N个的中间选择 M个 
    int minn=INF;
    for (int i=1;i<=N-M+1;i++){//从i开始杀起 
        int res=sum[i+M-1]-sum[i-1]+b[i]*(i-1);
		//前缀和优化 
        minn=min(minn,res);
    }
    return minn;
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
	cin>>n>>m;
	for (int i=1;i<=n;i++){
	   	cin>>a[i];
	}
	sort(a+1,a+1+n,cmp);
	for (int i=0;i<=m;i++){//用x1扫后面i个 
	    int res=0;
	    for (int j=n;j>=n-i+1;j--){
	    	res+=a[j];
		}
	    for (int j=1;j<=n-i;j++){
			//前面 n-i个因为运气不好也被扫了 
	    	b[j]=a[j]-a[n-i+1];
	    	//b表示剩余血量
			res+=a[n-i+1];
			sum[j]=sum[j-1]+b[j];
			//前缀和 
		}
	    ans=min(ans,solve(n-i,m-i)+res);
    }
	cout<<ans<<endl;
    return 0;
}
```
