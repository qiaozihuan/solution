因为加的数可以无限大，所以只要对一个区间进行操作，就可以确保这个区间的数与区间外的数不同。将整个区间划分成多个极长无重复子段，那么只需要保证任意两个段所加上得数不一样。对段的数量进行分讨，设段数为 $M$。

- $M=1$。说明整段序列两两不同，答案为 $0$。
- $M$ 为偶数。答案为 $\frac {M}{2}$，将两两分组，具体构造如下。![](https://cdn.luogu.com.cn/upload/image_hosting/hct7rtmw.webp)
- $M$ 为奇数。首先按上面的构造，答案为 $\lceil \frac{M}{2} \rceil$。然后考虑如果第一段和最后一段两两不同，那么可以不操作他们，答案为 $\lfloor \frac{M}{2} \rfloor$。一开始我们找极长无重复子段是从左往右的，但这样可能使第一段过长，导致与最后一段冲突。所以，我们再从右往左找，然后比较第一次的最后一段和第二次的第一段。为什么这样是对的？因为我们仅改变左段最多只会增加一段，而当 $M$ 为奇数时，$\frac {M+1}{2}=\lceil \frac{M}{2} \rceil$。那为什么偶数不需要考虑这种情况？因为当 $M$ 为奇数时，$\frac {M}{2}=\lfloor \frac{M}{2} \rfloor$。

```
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+7;
int n,a[N],List[N],cnt;
int vis[N];
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i],List[i]=a[i];
	stable_sort(List+1,List+n+1);
	int tot=unique(List+1,List+n+1)-List-1;
	for(int i=1;i<=n;i++)a[i]=lower_bound(List+1,List+tot+1,a[i])-List;
	int lst=1;cnt=1;
	for(int i=1;i<=n;i++){
		if(vis[a[i]]>=lst)cnt++,lst=i;
		vis[a[i]]=i;
	}
	if(cnt==1){cout<<0;return 0;}
	if(cnt%2==0){cout<<cnt/2;return 0;}
	fill(vis+1,vis+tot+1,n+1); 
	int suf=n;
	for(int i=n;i>=1;i--){
		if(vis[a[i]]<=suf)suf=i;
		vis[a[i]]=i;
	}
	fill(vis+1,vis+tot+1,0);
	for(int i=lst;i<=n;i++)vis[a[i]]=1;
	bool f=1;
	for(int i=1;i<=suf;i++){
		if(vis[a[i]]){f=0;break;}
	}
	cout<<(f==1?(cnt-1)/2:(cnt+1)/2);
	return 0;
}
```
