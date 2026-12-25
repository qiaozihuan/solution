喜欢出 [Erdos 问题](https://www.cas.cn/kj/202605/t20260525_5110809.shtml)的出题人们你们好啊！

---

$n$ 比较小，所以如果你的数值量级是线性的完全不要紧，系数大一点就可以了（$7$ 左右）。

将所有点排成正方形，全体缩 $\sqrt{65}$ 倍，由 $65=4^2+7^2=1^2+8^2$，则最多时每个点将有 $16$ 个与之相连。小数据的时候形成不了怎么办呢，缩 $\sqrt 5$ 倍，这样中心每个点将有 $8$ 个与之相连。

由此通过本题。

```cpp
#include<bits/stdc++.h>
#define int long long
#define lb(x) (x&-x)
#define endl "\n"
using namespace std;
int n;
map<pair<int,int> ,int>mp;
signed main(){
//	freopen("testin.in","r",stdin);
//	freopen("test.out","w",stdout);
	int T;
	cin>>T;
//	cout<<T<<endl;
	int ggcnt = 1;
	while(T--){
		cin>>n;
//		cout<<n<<endl;
		int g = sqrtl(n);
		int cnt = 0;
		if(n>=480){
			for(int i = 1;i<=g+1;i++){
				for(int j = 1;j<=g+1;j++){
					int x = (long double)(i*1.0*(1.0/sqrtl(65))*10000000000000),y = (long double)(j*1.0*(1.0/sqrtl(65))*10000000000000);
					cout<<x<<" "<<y<<endl;
					cnt++;
					if(cnt>=n)break;
				}
				if(cnt>=n)break;
			}
			continue;
		}
		for(int i = 1;i<=g+1;i++){
			for(int j = 1;j<=g+1;j++){
				int x = (long double)(i*1.0*(1.0/sqrtl(5))*10000000000000),y = (long double)(j*1.0*(1.0/sqrtl(5))*10000000000000);
				cout<<x<<" "<<y<<endl;
				cnt++;
				if(cnt>=n)break;
			}
			if(cnt>=n)break;
		}
		
		if(cnt!=n)cout<<"!!!!!!!!!"<<endl;
	} 
	
	return 0;
}
/*
c&hf.
*/

```


事实上，该问题为著名的单位距离猜想问题，其形式为，是否存在一种构造方式，使得点对的量级达到 $O(n^{1+\epsilon})$。该问题已由 GPT 老师在今年的六月给出了可行的构造，而后一众数学家将 $\epsilon$ 提升至约 $0.014$，感兴趣的同学可以自行搜索学习。
