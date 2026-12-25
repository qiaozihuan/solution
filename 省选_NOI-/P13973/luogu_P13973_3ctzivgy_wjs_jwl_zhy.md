考虑确定一定的东西，分母比较有用，所以我们枚举每个数，再得出将它作为区间最小值的区间，这一步是简单的，二分或者单调栈均可。

接着考虑搞出来分子，枚举分子显然是不优的，因为很多个不同的分子都指向同一个商，所以我们考虑枚举商，反向推出这个区间最大值的范围。

注意固定左边或者右边，区间最大值具有单调性，所以可以自然地想到二分求出范围。

最后注意一下要**正好**为枚举的商，所以容斥一下或者再二分两次求出来范围，二分比较繁琐但更好理解更稳定。

最后分析一下复杂度，我赛时就是因为这个原因否定了正解的正确性，先分析一次确定了区间最大最小值的花费，很显然是 $\log n$ 的，再计算一共需要多少次，由于题目里说过：

> 数组中的元素均为互不相同的正整数。

所以可以视为乘上一个调和级数，可以视为再乘一个 $\log n$ 和 $n$ 可以通过。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,a[600001];
int st[600001][20],sum,st2[600001][20];
int Log[600001];
int get_min(int l,int r){
	int lo=Log[r-l+1]; 
	return min(st2[l][lo],st2[r-(1<<lo)+1][lo]);
}
int get_max(int l,int r){
	int lo=Log[r-l+1]; 
	return max(st[l][lo],st[r-(1<<lo)+1][lo]);
}
bool check1(int l,int r,int i){
	if(get_min(l,r)==a[i])return 1;
	return 0;
}
bool check2(int l,int r,int ax){
	if(get_max(l,r)>ax)return 0;
	return 1;
}
int get(int l1,int r1,int maxn,int i){
	if(maxn < a[i]) return 0;
	int l2,r2;
	int l=l1,r=i;
	int ans=i,mid;
	while(l<=r){
		mid=(l+r)/2;
		if(check2(mid,i,maxn))ans=mid,r=mid-1;
		else l=mid+1;
	}
	l2=ans;
	ans=i;
	l=i,r=r1;
	while(l<=r){
		mid=(l+r)/2;
		if(check2(i,mid,maxn))ans=mid,l=mid+1;
		else r=mid-1; 
	}
	r2=ans;
	int len1=i-l2+1,len2=r2-i+1;
	return len1*len2;
}
signed main()
{
	Log[1]=0;
    for(int i=2;i<=300009;i++) Log[i]=Log[i/2]+1;
//	freopen("ratiosum.in","r",stdin);
//    freopen("ratiosum.out","w",stdout);
    ios::sync_with_stdio(false); cin.tie(0);
    cin>>n;
    int M=0;
    for(int i=1;i<=n;i++)cin>>a[i],st[i][0]=st2[i][0]=a[i],M=max(M,a[i]);
    if(n==1){
        cout<<1;
        return 0;
    }
    for(int j=1;j<=20;j++)
		for(int i=1;i<=n-(1<<j)+1;i++){
			int u=i+(1<<(j-1));st[i][j]=max(st[i][j-1],st[u][j-1]);
			st2[i][j]=min(st2[i][j-1],st2[u][j-1]);
		}
	for(int i=1;i<=n;i++){
		int mn=a[i];
		int l1,r1;
		int l=1,r=i,ans=i,mid;
		while(l<=r){
			mid=(l+r)/2;
			if(check1(mid,i,i))ans=mid,r=mid-1;
			else l=mid+1;
		} 
		l1=ans;
		l=i,r=n;
		ans=i;
		while(l<=r){
			mid=(l+r)/2;
			if(check1(i,mid,i))ans=mid,l=mid+1;
			else r=mid-1;
		}
		r1=ans;
	    for(int j=1;j*a[i]<=M;j++){
	    	sum+=(long long)j*(get(l1,r1,a[i]*(j+1)-1,i)-get(l1,r1,a[i]*j-1,i)); 
		}
	}
	cout<<sum;
 	return 0;
}
```
:::
