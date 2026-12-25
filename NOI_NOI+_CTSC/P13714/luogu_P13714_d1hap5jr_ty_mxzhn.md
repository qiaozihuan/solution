最短路和我的解法没有任何关系。

因为每一个数位要么不变要么被最后一次修改达成目标，所以我们在一个数最后一次修改时固定住这个数位。

我们转移时钦定一个集合 $S$，表示在操作过程中我们需要保持这个集合里的数位不变。然后我们每次转移一个数 $T$。这个 $T$ 表示 and 和 or 操作都只会修改 $T$ 的数位。

现在你转移的这个 $T$ 有可能会把一些最后不该变成 $1$ 的数位变成 $1$，这个时候你就不能保持这个数位以后不变了。如果你把最后应该变成 $1$ 的数位变成了 $1$，那么你就可以选择把这个数位固定住。

你发现这样转移复杂度爆炸，那你转化一下，你现在如果可以固定住就一定先固定住，然后就可以再解除一些固定位。

考虑初始状态，只要固定住的数位 $x$ 和 $y$ 相同即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

int T;
int n,k,x,y;
int a[100007],b[100007],c[100007],d[100007];
long long AND[100007],OR[100007];
int t0[100007],t1[100007];
long long dp[100007];
void Subt(){
	cin>>n>>k>>x>>y;
	int L=(1<<k)-1;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) cin>>b[i];
	for(int i=1;i<=n;i++) cin>>c[i];
	for(int i=1;i<=n;i++) cin>>d[i];
	for(int i=0;i<(1<<k);i++) AND[i]=OR[i]=0x3f3f3f3f3f3f3f3f;
	for(int i=1;i<=n;i++){
		int O=(~a[i])&L,P=b[i];
		AND[O]=min(AND[O],c[i]*1ll);
		OR[P]=min(OR[P],d[i]*1ll);
	}
	for(int i=0;i<(1<<k);i++){
		t0[i]=t1[i]=1;
		dp[i]=0;
		for(int j=0;j<k;j++){
			if((i>>j)&1){
				int X=(x>>j)&1,Y=(y>>j)&1;
				if(Y==1) t0[i]=0;
				if(Y==0) t1[i]=0;
				if(X!=Y) dp[i]=0x3f3f3f3f3f3f3f3f;
			}
		}
		//cout<<t0[i]<<" "<<t1[i]<<" "<<dp[i]<<endl;
	}
	for(int S=0;S<(1<<k);S++){
		int SS=(~S)&L;
		for(int T=SS;T>0;T=(T-1)&SS) dp[S]=min(dp[S],dp[S|T]);
		if(dp[S]>=0x3f3f3f3f3f3f3f3f) continue;
		for(int T=SS;T>0;T=(T-1)&SS){
			//cout<<S<<" "<<T<<endl;
			if(AND[T]<0x3f3f3f3f3f3f3f3f){
				int t=T&(~y); 
				dp[S|t]=min(dp[S|t],dp[S]+AND[T]);
			}
			if(OR[T]<0x3f3f3f3f3f3f3f3f){
				int t=T&y; 
				dp[S|t]=min(dp[S|t],dp[S]+OR[T]);
			}
		}
	}
	if(dp[L]<0x3f3f3f3f3f3f3f3f) cout<<dp[L]<<endl;
	else cout<<-1<<endl;
}
signed main(){
	cin>>T;
	while(T--) Subt();
	return 0;
}
```
