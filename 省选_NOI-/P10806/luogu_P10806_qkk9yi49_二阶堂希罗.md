容易想到二分，接下来就是 check 部分。

首先想到从左向右枚举洒水器，如果需要向左就向左，否则向右。但是会出现向左的洒水器使得前一个洒水器无效的情况，因此此时需要将前一个洒水器掰到右边。

并且这种情况可能串联，因此采用打标记处理，这样只用最后判断方向即可。

上代码：

```cpp
#include<iostream>
#include<cstdio>
#define int long long
using namespace std;
int n,m,s[200005],f[200005],gx[200005];
int wap[200005]; 
char ans[200005];
bool check(int x){
	int j=1;
	for(int i=1;i<=n&&j<=m;i++){
		if(f[j]<s[i]){
			ans[i]='L';gx[i]=f[j];
			if(f[j]<s[i]-x) return false;
			while(j<=m&&f[j]<=s[i]) j++;
			if(ans[i-1]=='L'&&gx[i-1]>=s[i]-x){ 
				wap[i]=1;
				while(j<=m&&f[j]<=s[i-1]+x) j++;
			}
		}else{
			ans[i]='R';
			while(j<=m&&f[j]<=s[i]+x) j++;
		}
	}
	for(int i=n;i>0;i--){
		if(wap[i]){
			wap[i]=0;wap[i-1]=0;
			ans[i-1]='R';
		}
	}
	if(j>m) return true;
	else return false;
}
signed main(){
//	freopen("water.in","r",stdin);
//	freopen("water.out","w",stdout);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>s[i],ans[i]='R';
	for(int i=1;i<=m;i++) cin>>f[i];
	int l=0,r=1e9;
	while(l<r){
		int mid=(l+r)/2;
		if(check(mid)) r=mid;
		else l=mid+1;
	}
	if(check(r)){
		cout<<r<<endl;
		for(int i=1;i<=n;i++) cout<<ans[i];
	}else cout<<-1<<endl;
	return 0;
}
```
