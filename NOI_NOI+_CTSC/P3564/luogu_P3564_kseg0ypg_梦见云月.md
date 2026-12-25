挂了两发，弱弱，哭哭。

一看时间，$O(n\log n)$，气气。

这种东西很经典吧，正反前缀和非负的东西，单调栈维护。

考虑如何统计最长区间。

对于 $[l,r]$，实际上就是保证 $\forall i \in [l,r],sum_i-sum_{l-1} \ge 0$。后缀同理。

对于每个 $i$ 求出左右两端符合条件最近到哪里就不符合条件了，记作 $L_i,R_i$。

如果 $i<j$ 能够尝试更新答案，必须满足 $L_j<i<j<R_i$。

对于这个东西，我们枚举 $i$，$j$ 的范围只有 $[i+1,R_{i-1}-1]$，对于这个区间我们可以二分，确定最大的一个 $j$，满足 $L_j<i$，st 表预处理即可。

总时间复杂度 $O(n\log n)$，感觉能降，但是写挂了，还是算了吧。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
int a[1000005];
int st[1000005];
int top;
int L[1000005];
int R[1000005];
int sum[1000005];
int mus[1000005];
int len[1000005];
int ans;

int stl[1000005][21];

inline int findmin(int l,int r){
	int x=len[r-l+1];
	return min(stl[l][x],stl[r-(1<<x)+1][x]);
}

inline int get(int l,int r,int lim){
	if (findmin(l,r)>=lim){
		return -1;
	}
	int ll=l;
	int rr=r;
	int pos=l; 
	while (ll<=rr){
		int mid=(ll+rr)/2;
		if (findmin(mid,r)>=lim){
			rr=mid-1;
		}
		else{
			ll=mid+1;
			pos=mid;
		}
	}
	return pos;
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	len[1]=0;
	for (int i=2;i<=n+1;i++){
		len[i]=len[i/2]+1;
	}
	for (int i=1;i<=n;i++){
		char c;
		cin>>c;
		if (c=='j'){
			a[i]=-1;
		}
		else{
			a[i]=1;
		}
	}
	for (int i=1;i<=n;i++){
		sum[i]=sum[i-1]+a[i]; 
	}
	for (int i=n;i>=1;i--){
		mus[i]=mus[i+1]+a[i];
	}
	
	for (int i=0;i<=n;i++){
		while (top && sum[st[top]]>sum[i]){
			R[st[top]]=i;
			top--;
		}
		st[++top]=i;
	}
	while (top){
		R[st[top]]=n+1;
		top--;
	}
	for (int i=n+1;i>=1;i--){
		while (top && mus[st[top]]>mus[i]){
			L[st[top]]=i;
			top--;
		}
		st[++top]=i;
	}
	while (top){
		L[st[top]]=0;
		top--;
	}
	
	for (int i=1;i<=n+1;i++){
		stl[i][0]=L[i];
	}
	for (int j=1;(1<<j)<=n+1;j++){
		for (int i=1;i+(1<<j)-1<=n+1;i++){
			stl[i][j]=min(stl[i][j-1],stl[i+(1<<(j-1))][j-1]);
		}
	}
	
	for (int i=1;i<=n;i++){
		if (a[i]==-1){
			continue;
		}
		if (R[i-1]<=i){
			continue;
		}
		int pos=get(i+1,R[i-1],i);
		if (pos!=-1){
			ans=max(ans,pos-i);
		}
	}
	cout<<ans;
	return 0;
}
```
