# 思路：
以下称想要结果尽可能多的人为 A，想要结果尽可能少的人为 B。

因为只有合并和两端删除两类操作，则每一次操作会使现有的堆数减 $1$，故只会操作 $n-1$ 次。

由此，我们可以根据 $n$ 和 $k$ 的奇偶性得到具体是谁走最后一步：若 $n\equiv k\pmod2$，则最后一步是 B 操作；否则最后一步是 A 进行操作。此结论可通过分类讨论证明。

而且，因为每次合并只能合并相邻两队石头，每次删除只能删除序列两端的石头，所以我们容易得到一个结论：最后所得到的值必为原序列的一个连续段。

若最后一步为 A 操作，则结果为原序列长度为 $\lfloor\frac{n}{2}\rfloor+1$ 且和最小的连续段。  
证明：因为 B 最多删除 $\lfloor\frac{n-1}{2}\rfloor$ 堆石头，所以至少剩下 $n-\lfloor\frac{n-1}{2}\rfloor=\lfloor\frac{n}{2}\rfloor+1$ 堆石头。因为 A 的最后一步是合并，所以最终的那堆恰好对应原序列的长度为 $\lfloor\frac{n}{2}\rfloor+1$ 的连续段。于是答案就是该长度的连续段的值的和的最小值。

若最后一步为 B 操作，那么我们可以进行二分答案来确定答案。我们二分答案 $x$，并将原序列分成尽可能多的段，且要求每段和 $\ge x$，若这样分成的段数大于 $\lfloor\frac{n}{2}\rfloor$，则最后结果可以大于等于 $x$。这样即可得到此情况的结果在博弈后的最终值。

# AC 代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,k;
int a[100010];
int spilt(int x){
	int cnt=0,s=0;
	for(int i=1;i<=n;i++){
		s+=a[i];
		if(s>=x){
			cnt++;
			s=0;
		}
	}
	return cnt;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++) cin>>a[i];
	if(n==1){
		cout<<a[1];
		return 0;
	}
	if(n%2!=k){
		int len=n/2+1,s=0,ans;
		for(int i=1;i<=len;i++) s+=a[i];
		ans=s;
		for(int i=1;len+i<=n;i++){
			s=s-a[i]+a[len+i];
			ans=min(ans,s);
		}
		cout<<ans;
	}
	else{
		int l=1,r=1e9;
		while(l<=r){
			int mid=l+r>>1;
			if(spilt(mid)>n/2) l=mid+1;
			else r=mid-1;
		}
		cout<<r;
	}
	return 0;
}
```
