SD 省集模拟赛 T1，拼尽全力无法做出。

既然和中点有关，那我们先按照 $n$ 奇偶性分类讨论。

### $n$ 是偶数

这种情况是简单的。

此时如果有一个数出现了奇数次，无论如何也不可能使其平衡，故无解。

否则所有数出现次数都是偶数，对称放一下就行。

### $n$ 是奇数

首先考虑出现恰好 $1$ 次的数一定要放到中间，所以有两个这样的数就是无解。

否则我们把恰好出现 $1$ 次的数放到中间。这里还有没有数恰好出现 $1$ 次的情况，不过我们可以从某一个出现奇数次的数中拿一个过来放在中间。

因为出现次数是偶数的仍然可以对称放在两边，所以现在我们把问题转化成了：有**偶数种**数，每个数出现**奇数次**，要把它们排在中点两边使得每个数都满足条件。

继续转化，因为这里每个数出现奇数次且次数不为 $1$，我们继续从中剥离出偶数个对称放在两边，归纳到了所有数都出现 $3$ 次的情况。

此时，**我们有以下人类智慧构造**：

- 设一共有 $t$ 个数需要放，注意此时 $t$ 一定是偶数。

- 取出 $\frac{t}2$ 个数，将第 $i$ 个放在 $mid+i,mid+i+\frac{t}2,mid-2i-\frac{t}2$ 这三个位置。

- 对于剩下的 $\frac{t}2$ 个数，将第 $i$ 个放在 $mid-i,mid+\frac{3t}2-i+1,mid-\frac{3t}2+2i-1$。

可以证明，这样恰好可以铺满 $[mid-\frac{3t}2,mid-1]$ 和 $[mid+1,mid+\frac{3t}2]$，从而一定可以构造出解。

![](https://cdn.luogu.com.cn/upload/image_hosting/t69aytmz.png)

（上图为模拟赛时下发的大样例，实则十分直观，蓝色的都是 $3,6,1$，红色都是 $4,2,7$，观察大样例看出解法的概率似乎比直接构造高多了）

```cpp
#include<bits/stdc++.h>
#define N 200005
using namespace std;
int T,n,k,cnt[N],a[N],b[N];
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n>>k;
		for(int i=1;i<=k;++i)cnt[i]=0;
		for(int i=1;i<=n;++i){
			int x;cin>>x;++cnt[x];
		}
		int c=0;
		for(int i=1;i<=k;++i){
			if(cnt[i]%2)++c;
		}
		if(n%2==0){
			if(c)cout<<"NO\n";
			else{
				cout<<"YES\n";
				int l=1,r=n;
				for(int i=1;i<=k;++i){
					int x=cnt[i]/2;
					for(int j=0;j<x;++j)a[l++]=i;
					for(int j=0;j<x;++j)a[r--]=i;
				}
				for(int i=1;i<=n;++i)cout<<a[i]<<" ";
				cout<<'\n';
			}
		}
		else{
			int lxy=0,rr=0;
			for(int i=1;i<=k;++i){
				if(cnt[i]==1)++lxy,rr=i;
			}
			if(lxy>1)cout<<"NO\n";
			else{
				if(!lxy){
					for(int i=1;i<=k;++i){
						if(cnt[i]%2)rr=i;
					}
				}
				--cnt[rr];
				int mid=(n+1)/2;
				a[mid]=rr;
				int t=0;
				for(int i=1;i<=k;++i){
					if(cnt[i]%2)b[++t]=i,cnt[i]-=3;
				}
				for(int i=1;i<=t/2;++i){
					a[mid+i]=a[mid+i+t/2]=a[mid-i*2-t/2]=b[i];
				}
				for(int i=t/2+1;i<=t;++i){
					int id=i-t/2;
					a[mid-id]=a[mid+3*t/2-id+1]=a[mid-3*t/2+id*2-1]=b[i];
				}
				int l=1,r=n;
				for(int i=1;i<=k;++i){
					int x=cnt[i]/2;
					for(int j=0;j<x;++j)a[l++]=i;
					for(int j=0;j<x;++j)a[r--]=i;
				}
				cout<<"YES\n";
				for(int i=1;i<=n;++i)cout<<a[i]<<" ";cout<<'\n';
			}
		}
	}
	return 0;
}
```
