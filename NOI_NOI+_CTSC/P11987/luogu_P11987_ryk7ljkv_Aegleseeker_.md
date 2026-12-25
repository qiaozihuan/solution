不妨先认为起点固定且不可交换，考虑如何计算能获取多少种卡。显然 $(x,x)$ 是可被获得的，对于 $(x,y),x\neq y$，其不能被获得的充要条件是：第二个 $y$ 比第一个 $x$ 先出现。证明可以简单分类讨论一下。

一个经典的套路是将这类 $[1,n]$ 每个数都恰出现两次的序列转换为括号序列，先出现的是左括号，后出现的是右括号。那么不难发现不能被获取的卡的种类数等价于有多少对 $)($ 子序列存在。

那么再考虑可交换的情况下怎么尽可能的减少 $)($ 对数，显然每次至多且可以减少一对相邻的 $)($。因此在起点固定的情况下，若初始有 $A$ 对 $)($，则代价为 $X(K_q-(n^2-A))$。

因此有一个显然的 $O(n^2)$ 做法：预处理出以每个点为起点时的 $)($ 个数。考虑优化这个过程的求法就直接赢了。

而这个求法的优化也是容易的，考虑每次移动起点干的事情相当于是从最左侧删掉一个左括号，将中间某个右括号改成左括号，再从最右侧插入一个右括号。记录一个区间内左括号、右括号的个数即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
#define int long long
int n,x,q;
int a[N],c[N],vis[N],pos[N][2];
struct node{
	int cnt,val1,val2;
	bool operator <(const node &b)const{
		return cnt<b.cnt;
	}
}b[N];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n>>x;
	for(int i=1;i<=n*2;i++) cin>>a[i];
	for(int i=1;i<=n*2;i++) cin>>c[i];
	/*int res=0;
	for(int i=1;i<=n*2;i++){
		b[i].cnt=n*n;
		for(int j=1;j<=n*2;j++) vis[j]=0;
		int tmp=0;
		for(int j=1,pos=i;j<=n*2;j++,pos=pos%(n*2)+1){
			if(vis[a[pos]]==0) b[i].cnt-=tmp,vis[a[pos]]++;
			else tmp++;
		}
	}*/
	int res=0,tmp=0;
	for(int i=1;i<=n*2;i++){
		pos[a[i]][vis[a[i]]]=i;
		if(vis[a[i]]==0) res+=tmp,vis[a[i]]=1;
		else tmp++;
	}
	for(int i=1;i<=n*2;i++){
		b[i].cnt=n*n-res;
		res+=min((pos[a[i]][0]+2*n-i-1)%(2*n),(pos[a[i]][1]+2*n-i-1)%(2*n))+1-n;
	}
	for(int i=1;i<=n*2;i++) b[i].val1=c[i]-b[i].cnt*x,b[i].val2=c[i];
	sort(b+1,b+n*2+1);
	for(int i=2;i<=n*2;i++) b[i].val1=min(b[i].val1,b[i-1].val1);
	for(int i=n*2-1;i>=1;i--) b[i].val2=min(b[i].val2,b[i+1].val2);
	cin>>q;
	while(q--){
		int k;
		cin>>k;
		int pos=upper_bound(b+1,b+n*2+1,node{k,0,0})-b-1;
		int ans=4e18;
		if(pos) ans=min(ans,x*k+b[pos].val1);
		if(pos<n*2) ans=min(ans,b[pos+1].val2);
		cout<<ans<<'\n';
	}
	return 0;
}
```
