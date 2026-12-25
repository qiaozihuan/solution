首先交换相邻不同 $01$ 之后逆序对变化是 $1$。设左右逆序对个数为 $n_1,n_2$，所以有一种方案是对于左边或者右边内部调整，次数是 $\lvert n_1-n_2\rvert$。

发现如果我们跨过中点移动，变化量可能会很大，使得答案更优。

这里分为 $01$ 交换和 $10$ 交换，不难发现只有可能选其中的一种来调整（一次 $01$，一次 $10$ 就复原了），下面以 $01$ 交换为例。

我们暴力枚举交换次数，也就是说不断把左边的 $0$ 和右边的 $1$ 拉过去交换，每次交换之后用当前的移动次数 $+\lvert n_1-n_2\rvert$ 更新答案。注意每次选择是最靠近中轴线的 $0$ 和 $1$ 出来交换。 

时间复杂度 $O(n)$。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
const int maxn=2e5+10;
void cmax(ll &x,ll y){ x=x>y?x:y; }
void cmin(ll &x,ll y){ x=x<y?x:y; }
int n,a[maxn],b[2][2],c[2][2];
vector<int> vec[2][2];
ll n1,n2,tn1,tn2,ans=0; int cnt=0;
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=1;i<=2*n;i++) cin>>a[i];
	for(int i=n;i>=1;i--) vec[0][a[i]].pb(i),c[0][a[i]]++;
	for(int i=n+1;i<=2*n;i++) vec[1][a[i]].pb(i),c[1][a[i]]++;
	for(int i=1;i<=n;i++) cnt+=a[i],n1+=(a[i]==0)*cnt; cnt=0;
	for(int i=n+1;i<=2*n;i++) cnt+=a[i],n2+=(a[i]==0)*cnt;
	ans=abs(n1-n2);
	// swap 0,1
	for(int i:{0,1}) for(int j:{0,1}) b[i][j]=c[i][j];
	tn1=n1; tn2=n2; ll cur=0;
	for(int i=0;i<min(vec[0][0].size(),vec[1][1].size());i++){
		int p1=vec[0][0][i],p2=vec[1][1][i];
		int dl=n-p1,dr=p2-n-1;
		cur+=dl+dr+1; n1+=dl-c[0][1]; n2+=dr-c[1][0];
		cmin(ans,cur+abs(n1-n2));
		c[0][1]++; c[0][0]--;
		c[1][0]++; c[1][1]--;
	}
	//swap 10
	for(int i:{0,1}) for(int j:{0,1}) c[i][j]=b[i][j]; 
	n1=tn1; n2=tn2; cur=0;
	for(int i=0;i<min(vec[0][1].size(),vec[1][0].size());i++){
		int p1=vec[0][1][i],p2=vec[1][0][i];
		int dl=n-p1,dr=p2-n-1;
		cur+=dl+dr+1; n1+=c[0][1]-dl; n2+=c[1][0]-dr;
		cmin(ans,cur+abs(n1-n2));
		c[0][1]--; c[0][0]++;
		c[1][1]++; c[1][0]--; 
	}
	cout<<ans;
	return 0;
}
```
