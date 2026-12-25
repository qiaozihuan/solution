### 思路

容易发现两个旋律 $A,B$ 等价的条件相当于 $\forall i \sum\limits_{j=1}^{n}[a_j<a_i]=\sum\limits_{j=1}^{n}[b_j<b_i]$，即每个位置在序列中的排名相同。

考虑哈希维护，每次加一个数，先算出他自己的排名，再在原序列中把大于他的加一，因为值域很小，所以直接开个桶记录一下即可，删除一个数也是类似的。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
const int B=31,mod=1e9+7;
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,s,pw[100010],T,cnt[26],sum[26],a[100010],b[100010];
signed main(){
	n=read();m=read();s=read();for(int i=1;i<=n;i++) a[i]=read();for(int i=1;i<=m;i++) b[i]=read();
	pw[0]=1;for(int i=1;i<=m;i++) pw[i]=pw[i-1]*B%mod;
	for(int i=1;i<=m;i++){
		cnt[b[i]]++;for(int i=1;i<=s;i++) (sum[i]*=B)%=mod;sum[b[i]]++;
		(T*=B)%=mod;for(int j=1;j<b[i];j++) (T+=cnt[j])%=mod;for(int j=b[i]+1;j<=s;j++){(T+=sum[j])%=mod;}
	}memset(cnt,0,sizeof(cnt));memset(sum,0,sizeof(sum));
	int res=0;for(int i=1;i<=m;i++){
		cnt[a[i]]++;for(int i=1;i<=s;i++) (sum[i]*=B)%=mod;sum[a[i]]++;
		(res*=B)%=mod;for(int j=1;j<a[i];j++) (res+=cnt[j])%=mod;for(int j=a[i]+1;j<=s;j++){(res+=sum[j])%=mod;}
	}
	auto del=[&](int x){
		(sum[a[x]]-=pw[m-1]-mod)%=mod;cnt[a[x]]--;for(int i=a[x]+1;i<=s;i++) (res-=sum[i]-mod)%=mod;
		int rk=0;for(int i=1;i<a[x];i++) rk+=cnt[i];(res-=rk*pw[m-1]%mod-mod)%=mod;
	};
	auto add=[&](int x){
		cnt[a[x]]++;for(int i=1;i<=s;i++) (sum[i]*=B)%=mod;sum[a[x]]++;
		(res*=B)%=mod;for(int j=1;j<a[x];j++) (res+=cnt[j])%=mod;for(int j=a[x]+1;j<=s;j++){(res+=sum[j])%=mod;}
	};
	vector<int>ans;if(!(res^T)) ans.push_back(1);
	for(int i=2;i+m-1<=n;i++){del(i-1);add(i+m-1);if(!(res^T)) ans.push_back(i);}cout<<ans.size()<<'\n';for(auto i:ans) cout<<i<<'\n';
	return 0;
}
```
