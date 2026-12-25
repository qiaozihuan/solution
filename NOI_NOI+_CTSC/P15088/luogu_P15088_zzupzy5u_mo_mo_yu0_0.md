注意到 $0\sim 9$，一定有什么深意。考虑 $n=10^{100}$ 时一定无解。于是我们注意到会存在一个无解分界点。

发现 $n=20$ 时，最有力的构造是 $01234567890123456789$。发现还是无解。所以 $n\ge 20$ 答案为 `No`。

考虑 $n\le 20$，直接状压 dp 就做完了。

```c++
#include<bits/stdc++.h>
using namespace std;

int n;
const int N=4e7+10;
char ch[N];
bool dp[N];

void solve(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>ch[i];
	if(n>=20){
		cout<<"No\n";
		return;
	}
	for(int S=1;S<(1<<n);S++){
		int popcnt=__builtin_popcount(S);
		vector<int>states;
		int pre=0,flag=0;
		for(int i=1;i<=n;i++){
			if(S>>(i-1)&1){
				states.push_back(S-(1<<(i-1)));
				if(pre==ch[i]){
					flag=1;
				}
				pre=ch[i];
			}
		}
		if(flag){
			dp[S]=1;
			continue;
		}
		if(n%2==popcnt%2){
			bool flag=1;
			for(int x:states){
				if(dp[x]==0)flag=0;
				if(!flag)break; 
			}
			dp[S]=flag;
		}
		else{
			bool flag=0;
			for(int x:states){
				if(dp[x]==1)flag=1;
				if(flag)break;
			}
			dp[S]=flag;
		}
	}
	cout<<(dp[(1<<n)-1]?"No\n":"Yes\n");
}

signed main(){
	freopen("digital.in","r",stdin);
	freopen("digital.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	
	int T;cin>>T; 
	for(int _=1;_<=T;_++){
		solve();
	} 

	return 0;
}


```
