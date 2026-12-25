建出笛卡尔树，每个点支配的是一个区间。

对于 $L=R$ 直接二分答案即可。

对于 $R\le 3\times 10^5$ 直接开个堆把所有可能答案扔进去每次取出来一个最小的即可。

那么结合一下，先二分出 $L$ 的答案，然后再把大于 $ ans_L$ 的的扔进去每次取出来一个最小的即可。

时间复杂度 $O(n\log^2 n)$，写的好一点就是 $O(n\log n)$。

:::info[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=300010;
int a[N],ql[N],qr[N],stk[N];
int nw[N*20],id[N*20],lim[N*20];
int n,x,y;
int check(int mid){
	int res=0;
	for(int i=1;i<=n;i++){
		int len=mid/a[i]-1;
		if(i-ql[i]<qr[i]-i){
			for(int j=0;j<=i-ql[i];j++){
				if(j<=len){
					res+=min(len-j,qr[i]-i)+1;
				}
			}
		}else{
			for(int j=0;j<=qr[i]-i;j++){
				if(j<=len){
					res+=min(len-j,i-ql[i])+1;
				}
			}
		}
	}
	return res;
}
struct node{
	int x,y;
	bool operator <(const node &cmp)const{
		return cmp.y<y;
	}
};
priority_queue<node>q;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	cin>>x>>y;
	int top=0;
	for(int i=1;i<=n;i++){
		while(top&&a[stk[top]]>=a[i])top--;
		if(top)ql[i]=stk[top]+1;
		else ql[i]=1;
		stk[++top]=i;
	}
	top=0;
	for(int i=n;i>=1;i--){
		while(top&&a[stk[top]]>a[i])top--;
		if(top)qr[i]=stk[top]-1;
		else qr[i]=n;
		stk[++top]=i;
	}
	int l=1,r=1e15,best=0;
	while(l<=r){
		int mid=(l+r)>>1;
		if(check(mid)>=x){
			best=mid;
			r=mid-1;
		}else
			l=mid+1;
	}
	int qwq=check(best);
	if(qwq>=y){
		for(int i=x;i<=y;i++)
			cout<<best<<' ';
		cout<<'\n';
		return 0;
	}
	for(int i=x;i<=qwq;i++)cout<<best<<' ';
	int tot=0,sz=y-qwq;
	for(int i=1;i<=n;i++){
		int len=best/a[i]-1;
		if(i-ql[i]<qr[i]-i){
			for(int j=0;j<=i-ql[i];j++){
				tot++;id[tot]=i;lim[tot]=j+qr[i]-i+1;
				if(j<=len){
					int k=min(len-j,qr[i]-i)+1;
					nw[tot]=j+k+1;
					q.push({tot,nw[tot]*a[i]}); 
				}else{
					nw[tot]=j+1;
					q.push({tot,nw[tot]*a[i]});
				}
			}
		}else{
			for(int j=0;j<=qr[i]-i;j++){
				tot++;id[tot]=i;lim[tot]=j+i-ql[i]+1;
				if(j<=len){
					int k=min(len-j,i-ql[i])+1;
					nw[tot]=j+k+1;
					q.push({tot,nw[tot]*a[i]}); 
				}else{
					nw[tot]=j+1;
					q.push({tot,nw[tot]*a[i]});
				}
			}
		}
	}
	while(sz){
		node f=q.top();q.pop();
		int i=id[f.x];
		int t=f.x;
		if(nw[t]>lim[t])continue;
		cout<<f.y<<' ';
		if(nw[t]!=lim[t]){
			nw[t]++;
			q.push({t,nw[t]*a[i]});
		}
		sz--;
	}
	return 0;
}
```
:::
