我就知道 2026 年已经没人做过方差了。

看到 $a_{i-1} \oplus a_i \oplus a_{i+1}$ DNA 动了，那么操作相当于任意重排差分序列。下记差分序列 $b$.

考察递增怎么刻画，在做前缀和时，$a_i=a_{i-1} \oplus b_i$，那么要求 $b_i$ 的最高位 $1$ 在 $a_{i-1}$ 是 $0$。

按最高位从高往低插入每一个元素，能否插入只需要检查当前允许插入的空位个数是否足够，维护空位个数只需要看当前已经插入的元素中，在这一位是 $1$ 的元素个数即可。

话说我将题目喂给 Grok 结果它思考了两分钟就切掉了，速度大约是我的 20 倍，令人汗颜。这或许解释了这个题为什么在赛时能够过一车。

复杂度 $O(Tn \log v)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int T,n,a[1000005],b[1000005],cnt[65],flag;
vector<int> v[65];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n;
		for(int i=1;i<=n;i++) cin>>a[i];
		for(int i=2;i<=n;i++){
			b[i]=a[i]^a[i-1];
			if(b[i]) v[__lg(b[i])].push_back(b[i]);
		}
		flag=true;
		for(int i=60;i>=0;i--){
			if((int)v[i].size()>cnt[i]+(bool)(!(a[1]&(1ll<<i)))){
				flag=false; 
				break;
			}
			for(int x:v[i]){
				for(int j=i-1;j>=0;j--) if(x&(1ll<<j)) cnt[j]++;
			}
		}
		if(flag) cout<<"YES"<<'\n';
		else cout<<"NO"<<'\n';
		for(int i=0;i<=60;i++) cnt[i]=0,v[i].clear();
	} 
	return 0;
}
```
