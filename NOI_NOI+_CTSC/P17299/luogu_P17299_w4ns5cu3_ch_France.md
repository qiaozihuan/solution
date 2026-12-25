[点击此处食用更佳。](https://www.luogu.com.cn/article/w4ns5cu3)

## 思路：

阅读完题目后我们可以很显然的发现无论怎么样分，小木棍的总长度是不变的，小木棍的个数也是不变的。设 $tot$ 为小木棍的总长度，最后分成了 $k$ 根长度相同的小木棍，需要满足 $tot \bmod k=0$ 这一条件。根据这个观察，我们发现 $k$ 是 $tot$ 的因数，由于计算后得知 $tot \le 10^{12}$，但是因数数量并不是很多，我们只需要对每一个合法的 $k$ 计算一次答案即可。

计算答案直接模拟就可以了，如果前一个数没有达到标准值，那么就进行一次操作，多余的往后推。如果往前补到标准值之后，剩余部分仍然超过了标准值，那么这就是不合法的。

现在让我们继续优化。

首先，我们发现，如果标准值小于原序列中某根小木棍长度的一半，那么肯定是不合法的。同时，我们注意到每一次操作只会删掉一个数，也就是说我们最后要保留 $k$ 个数，至少要进行 $n-k$ 次操作。如果我们当前的最优解是 $Ans$，那些 $k$ 较小的一定不会成为答案，直接停止枚举即可。

## Code:
```cpp
#include<bits/stdc++.h>
#define int long long
#define I_love_ch ios::sync_with_stdio(0)
#define China cin.tie(0)
#define France cout.tie(0)
#define ch_France return 0
#define By_ch_France return
#define ch_France_calc return ans
using namespace std;
int t,n,a[1000010],aa[1000010];
int calc(int k){
	for(int i=1;i<=n;i++){
		a[i]=aa[i];
	}
	a[n+1]=0;
	int ans=0,pre=0;
	if(a[1]>k){
		a[2]+=a[1]-k;
		ans++;
	}
	else if(a[1]<k) pre=a[1];
	for(int i=2;i<=n;i++){
		if(pre==0){
			if(a[i]>k){
				ans=1e9;
				ch_France_calc;
			}
			else if(a[i]<k) pre=a[i];
		}
		else{
			ans++;
			if(a[i]+pre<k) pre+=a[i];
			else{
				a[i]=a[i]-(k-pre);
				a[i+1]+=a[i];
				pre=0;
				if(a[i]>k){
					ans=1e9;
					ch_France_calc;
				}
			}
		}
	}
	if(pre||(a[n+1]!=k&&a[n+1]!=0)){
		ans=1e9;
		ch_France_calc;
	}
	ch_France_calc;
}
void solve(){
	int tot=0,maxx=0,ans=1e18;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		tot+=a[i];
		maxx=max(maxx,a[i]/2);
	}
	for(int i=1;i<=n;i++){
		aa[i]=a[i];
	}
	if(n==1){
		cout<<"0"<<"\n";
		By_ch_France;
	}
	for(int i=n;i>=1;i--){
		if(n-i>ans) break;
		if(tot%i!=0) continue;
		int k=tot/i;
		if(k<=maxx) continue;
		ans=min(ans,calc(k));
	}
	cout<<ans<<endl;
}
signed main(){
	I_love_ch;
	China;
	France;
	cin>>t;
	while(t--){
		solve();
	}
	ch_France;
}
```
## 致谢：

感谢 dalao：[@kac17](https://www.luogu.com.cn/user/745484) 的题解给我的一些启发。

## 卷尾语：

这是本蒟蒻的第一篇紫题题解，管理员大大求过。
