wow，真是水紫。我要申请降降降了。

首先必须谴责一下这个题目描述啊，不像是人读的。

记相遇位置的颜色为 $s=x_m=y_l$，考虑对于每个 $c_i=s$。问题变成：

求出一个 $l_i$ 使得存在 $[l_i,i]$ 的子序列为 $x$。

具体地就是求出每个 $x$ 序列前缀的最大左端点 $p_i$，每遇到一个其中的颜色，就可以 $p_i\gets p_{i-1}$ 更新。颜色唯一就是这样保证的复杂度。

同理可以得到 $r_i$ 使得存在 $[i,r_i]$ 的子序列为 $y$。（这里 $y$ 为翻转过的）。

完成这一托就只剩下开始时是相同颜色的事了，这个只与每个颜色第一个和最后一个出现位置有关，从而算出每个左端点的最大右端点。

做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,k;
int ml,mr,cid[1000005],a[1000005],cl[1000005],cr[1000005],lim[1000005];
int l[1000005],r[1000005],top,stk,maxr[1000005];
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	// freopen("meet.in","r",stdin);freopen("meet.out","w",stdout);
	cin>>n>>k;
	for(int i=1;i<=n;i++)cin>>a[i];
	cin>>ml>>mr;
	for(int i=1;i<=ml;i++)cin>>cl[i];
	for(int i=1;i<=mr;i++)cin>>cr[i];
	for(int i=1;i<=ml;i++)cid[cl[i]]=i;
	for(int i=1;i<=n;i++){
	//	if(!fir[a[i]])fir[a[i]]=i;
	//	lst[a[i]]=i;
		if(cid[a[i]]!=0){
			int now=cid[a[i]];
			if(now==1)lim[1]=i;
			else lim[now]=lim[now-1];
			if(now==ml)l[i]=lim[ml];
		//	cout<<i<<" "<<now<<" "<<lim[now]<<'\n';
		}	
	}
	for(int i=1;i<=k;i++)cid[i]=0;
	for(int i=1;i<=mr;i++)lim[i]=n+1;
	for(int i=1;i<=mr;i++)cid[cr[i]]=i;
	for(int i=n;i>=1;i--){	
		if(cid[a[i]]!=0){
			int now=cid[a[i]];
			if(now==1)lim[1]=i;
			else lim[now]=lim[now-1];
			if(now==mr)r[i]=lim[mr];
		}
		
	}
	for(int i=1;i<=k;i++)cid[i]=0;
	for(int i=1;i<=k;i++)lim[i]=0;
	for(int i=1;i<=n;i++){
		if(!cid[a[i]])cid[a[i]]=i;
		lim[a[i]]=i;
	}
	for(int i=1;i<=k;i++){
		if(cid[i]!=0){
			maxr[cid[i]]=max(maxr[cid[i]],lim[i]);
		}
	}
	for(int i=1;i<=n;i++)maxr[i]=max(maxr[i],maxr[i-1]);
	for(int i=1;i<=n;i++){
		if(cl[ml]==a[i]&&l[i]>1&&r[i]<n){
			int L=l[i],R=r[i];
			L--;R++;
			if(maxr[L]>=R)top++;
	}}
	cout<<top<<'\n';
	for(int i=1;i<=n;i++){
		if(cl[ml]==a[i]&&l[i]>1&&r[i]<n){
			int L=l[i],R=r[i];
			L--;R++;
			if(maxr[L]>=R)cout<<i<<" ";
	}}
	return 0;
}


```


关于颜色会重复，是否存在根号分治的做法呢？
