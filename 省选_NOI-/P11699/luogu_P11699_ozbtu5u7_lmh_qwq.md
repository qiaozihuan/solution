对每一段维护一个从左到右递增的单调栈和一个从右到左递增的单调栈，合并的时候推平中间凹下去的部分即可。

用链表维护这个单调栈，把每一段的长度和高度挂在最高的那个节点上面。每次根据排名查询对应段编号可以用树状数组。

注意单调栈相邻两个位置高度不能相等。时间复杂度 $O(n\log n)$。

建议降蓝。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=100007;
ll n,a[N],len[N],nxt[N],pre[N],ans[N],cnt[N];
void add(int x,int v){
	while(x<N){
		cnt[x]+=v;x+=x&-x;
	}
}
ll get(ll k){
	ll x=0;
	for (int i=16;~i;--i) if (x+(1<<i)<N&&k>cnt[x+(1<<i)]) k-=cnt[x+=(1<<i)];
	return x+1;
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n;
	for (int i=1;i<=n;++i){
		cin>>a[i];len[i]=1;add(i,1);
		nxt[i]=i+1;pre[i]=i-1;
	}
	for (int x,i=1;i<n;++i){
		cin>>x;
		int l=get(x),r=get(x+1);
		if (a[l]>a[r]){
			add(r,-1);ans[l]+=ans[r];
			x=pre[r];
			while(a[x]<=a[r]){
				len[r]+=len[x];ans[l]+=len[x]*(a[r]-a[x]);x=pre[x];
			}
			nxt[x]=r;pre[r]=x;
			cout<<ans[l]<<'\n';
		}
		else{
			add(l,-1);ans[r]+=ans[l];
			x=nxt[l];
			while(a[x]<=a[l]&&x!=r){
				len[l]+=len[x];ans[r]+=len[x]*(a[l]-a[x]);x=nxt[x];
			}
			if (x==r&&a[l]==a[r]){
				len[r]+=len[l];
				pre[r]=pre[l];nxt[pre[l]]=r;
			}
			else{pre[x]=l;nxt[l]=x;}
			cout<<ans[r]<<'\n';
		}
	}
	return 0;
}
```
