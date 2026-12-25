虽然和[那题](https://www.luogu.com.cn/problem/P5256)是双倍经验，但是我却使用了两种实现，双倍经验的快乐全部都没了 /dk。我们发现这题的不同数字**相对大小对答案有影响**。但是我们发现，这样数字对答案就会有贡献了，也就是说：不用把数字脱出之外。与那题同理，我们考虑动态维护**一个数字出现位置的哈希值**。然后我们**不能直接再给这些哈希值套哈希**了，这样**数字相对大小就会丢失**。所以我们考虑动态维护数值排名，每一个数的哈希值乘上排名，就可以得出**数字转排名的效果**。因为我们不想要更多的数据结构，所以观察到 $s\le 25$ 直接申请起飞。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
const int V=26+10,p=91,gp=917813,N=1e6+10;
int n,m,s,ans,a[N],b[N],bx[V],r[V];
ull hs[V],pw[N],sh[V];
vector<int>ap;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	pw[0]=1;
	for(int i=1;i<=1e6;i++)
		pw[i]=pw[i-1]*p;
	cin>>n>>m>>s;
	for(int i=1;i<=n;i++)
		cin>>a[i];
	ull hsb=0;
	for(int i=1;i<=m;i++)
		cin>>b[i],bx[b[i]]++;
	for(int i=1,rnk=0;i<=s;i++)if(bx[i])
		r[i]=++rnk,bx[i]=0;
	for(int i=1;i<=m;i++){
		for(int j=1;j<=s;j++) sh[j]*=p;
		sh[b[i]]++;
	}
	for(int j=1;j<=s;j++)
		hsb+=sh[j]*r[j];//,cout<<""<<j<<" in rnk "<<r[j]<<", h="<<sh[j]<<"\n";
	memset(r,0,sizeof(r));
	for(int i=1;i<=n;i++){
		if(i>m){
			//cout<<"bye bye "<<a[i-m]<<" =============================\n";
			bx[a[i-m]]--;
			if(!bx[a[i-m]]) r[a[i-m]]=0;
			for(int j=1,rnk=0;j<=s;j++)if(bx[j])
				r[j]=++rnk;
			hs[a[i-m]]-=pw[m-1];
		}
		bx[a[i]]++;
		for(int j=1,rnk=0;j<=s;j++)if(bx[j])
			r[j]=++rnk,
			hs[j]*=p;
		hs[a[i]]++;
		if(i>=m){
			ull hsa=0;
			for(int j=1;j<=s;j++)
				hsa+=hs[j]*r[j];//,cout<<""<<j<<" in rnk "<<r[j]<<", h="<<hs[j]<<"\n";;
			//cout<<"hsb="<<hsb<<", hsa="<<hsa<<"\n";
			if(hsa==hsb) ++ans, ap.push_back(i-m+1);
		}
	}
	cout<<ans<<"\n";
	for(auto v:ap) cout<<v<<"\n";
	return 0;
}
```
