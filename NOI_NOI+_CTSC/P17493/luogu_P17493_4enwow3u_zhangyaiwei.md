## 题意简述

给定一个排列 $p$，每一次操作会从 $[1,n]$ 中均匀随机选取一个正整数 $i$，将排列分成 $p_1,p_2,\dots,p_i$ 和 $p_{i+1},p_{i+2},\dots,p_n$，分别升序排序，问期望多少次操作可以将 $p$ 完全排成升序。

## 解题思路

首先，一个普通的排列似乎并没有什么有太大帮助的性质，但是进行一次操作就很特殊了。于是我们先枚举一下第一次操作的位置，但是要注意如果初始就是升序没必要进行第一次操作，直接输出 0。

对于一个执行过操作的排列，我们可以将其划分为 4 个段，在不同的段上面再次进行会得到不同的结果。

![](https://cdn.luogu.com.cn/upload/image_hosting/spghr7lm.webp)

（$P$ 为上一次操作的位置，左右两侧分别升序排好，蓝色部分为排到正确位置的一段前/后缀）

于灰色部分和蓝色部分的划分，我们只需要知道两个数：左边部分的最大值 $R$ 和右半部分的最小值 $L$，因此我们观察 $L$ 和 $R$ 在操作后如何变化。

如果在左右两端的蓝色部分操作，显然整个序列可以直接排好，接下来考虑在灰色部分进行操作。

![](https://cdn.luogu.com.cn/upload/image_hosting/wy71ijxn.webp)

如果操作的点 $P'$ 在 $P$ 左侧，此时所有大于 $P'$ 对应位置的数全部都集中在右侧，因此这些数都能被排到正确的位置，染成蓝色。此时 $R\leftarrow P'$，而 $L$ 显然不受影响（$L$ 一定小于左侧灰色的所有数）。

![](https://cdn.luogu.com.cn/upload/image_hosting/n2tavopg.webp)

如果操作的点 $P'$ 在 $P$ 右侧，情况也是类似的，所有小于 $P'$ 对应位置的数也都染成蓝色，注意此时 $P'$ 自身也被染色，因此 $L\leftarrow P'+1$，而 $R$ 不变。

因此我们可以设出 DP 状态 $f_{L,R}$，转移比较显然：

$$f_{L,R}=\frac{1}{n}\left(\sum_{i=L}^{p_i<p_R}f_{i+1,R}+\sum_{i=R}^{p_L<p_i}f_{L,i}\right)+1$$

注意到右边的求和中包含了 $f_{L,R}$ 自身，单独提出来再移项可得

$$f_{L,R}=\frac{1}{n-1}\left(n+\sum_{i=L+1}^{p_i<p_R}f_{i,R}+\sum_{i=R-1}^{p_L<p_i}f_{L,i}\right)$$

此时直接做的话，枚举第一次操作的位置 $O(n)$、状态 $O(n^2)$、转移 $O(n^4)$，总共 $O(n^4)$，无法通过。发现转移中的求和存在大量的重复计算，将求和用前缀和优化一起求出即可。

> 时间复杂度 $O(\sum n^3)$

## 代码

偷懒转移写的记忆化。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=605,Mod=998244353,INF=LLONG_MAX;
int T,n,ans,w,Inv[N],p[N],q[N],f[N][N],suml[N][N],sumr[N][N],t[N][N],tl[N][N],tr[N][N];
mt19937 rnd(time(0));
int Solve(int l,int r);
int lSolve(int l,int r){
	if(q[l]>q[r]) return 0;
	if(tl[l][r]==w) return suml[l][r];
	tl[l][r]=w;
	suml[l][r]=(lSolve(l+1,r)+Solve(l,r))%Mod;
	return suml[l][r];
}
int rSolve(int l,int r){
	if(q[l]>q[r]) return 0;
	if(tr[l][r]==w) return sumr[l][r];
	tr[l][r]=w;
	sumr[l][r]=(rSolve(l,r-1)+Solve(l,r))%Mod;
	return sumr[l][r];
}
int Solve(int l,int r){
	if(q[l]>q[r]) return 0;
	if(t[l][r]==w) return f[l][r];
	t[l][r]=w;
	f[l][r]=(n+lSolve(l+1,r)+rSolve(l,r-1))%Mod;
	return (f[l][r]*=Inv[n-1])%=Mod;
}
signed main(){
	Inv[1]=1;
	for(int i=2;i<=600;i++){
		Inv[i]=(Mod-Mod/i)*Inv[Mod%i]%Mod;
	}
	cin>>T;
	while(T--){
		cin>>n;
		int cnt=0;
		for(int i=1;i<=n;i++){
			cin>>p[i];
			cnt+=(p[i]==i);
		}
		if(cnt==n){
			cout<<0<<endl;
			continue;
		}
		ans=1;
		for(int i=1;i<n;i++){
			for(int j=1;j<=n;j++) q[j]=p[j];
			q[n+1]=INF;
			q[0]=-INF;
			sort(q+1,q+1+i);
			sort(q+1+i,q+1+n);
			w=rnd();
			ans+=Solve(i+1,i)+1;
			ans%=Mod;
		}
		cout<<ans*Inv[n]%Mod<<endl;
	}
}
```

## 鲜花

据说 @[JoeZYQ](https://www.luogu.com.cn/user/853792) 大佬一眼就瞪出了这道题的正解并且还有 $O(\sum n^2)$ 的爆标做法，但是我太菜了不会，ZYQ 实在是太巨了\bx。
