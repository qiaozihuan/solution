首先可以记搜，然后可以随机化贪心，然后可以退火。

但这个贪心确实难想。

考虑最后的形态必然是只剩一行或一列，那么这启发我们以行为主或以列为主来贪心。

这相当于为我们规定了一个优先级，在这个优先级下的贪心才是正确的，因为和最后的子结构是吻合的。

那我们两个都做一遍，是类似的，下面以行优先为例。

那么考虑我们的贪心策略应该是先把行删完，那么我们在过程中一定**不能删太多的列**，这样不符合结构，对答案不优。或者说，我们一次性删列，把列**留到一起删**是最优的（我们**答案下界正是这样的**，只删行或者只删列，~~这样看起来就是非常优美的~~）。

但是总有删列的时候，所以我们枚举删多少列，然后每次按照 “上下左右” 的顺序删，取最小则是对的。列优先同理。

具体证明看大神 Alex_wei 的题解吧。

#### $\mathrm{Code}$

------
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=2e3+5;
int n,m,K,fi[N][N],suml[N][N],sumr[N][N];
int ans=1e9+1;
int read(){
	char ch=getchar();int x=0,f=1;
	while(ch>'9'||ch<'0'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
	return x*f;
}
int main(){
	K=read(),m=read(),n=read();
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j)fi[i][j]=read();
	}
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j)sumr[i][j]=sumr[i][j-1]+fi[i][j];
	}
	for(int i=1;i<=m;++i){
		for(int j=1;j<=n;++j)suml[j][i]=suml[j-1][i]+fi[j][i];
	}
	for(int i=1;i<=m;++i){
		int lx=1,ly=1,rx=n,ry=m,ans1=0;
		while(lx<=rx&&ly<=ry){
			++ans1;
			if(sumr[lx][ry]-sumr[lx][ly-1]<=K){++lx;continue;}
			if(sumr[rx][ry]-sumr[rx][ly-1]<=K){--rx;continue;}
			if(suml[rx][ly]-suml[lx-1][ly]<=K&&ly<i){++ly;continue;}
			if(suml[rx][ry]-suml[lx-1][ry]<=K){--ry;continue;} 
			ans1=1e9+1;break;
		}ans=min(ans,ans1);
	}
	for(int i=1;i<=n;++i){
		int lx=1,ly=1,rx=n,ry=m,ans2=0;
		while(lx<=rx&&ly<=ry){
			++ans2;
			if(suml[rx][ly]-suml[lx-1][ly]<=K){++ly;continue;}
			if(suml[rx][ry]-suml[lx-1][ry]<=K){--ry;continue;} 
			if(sumr[lx][ry]-sumr[lx][ly-1]<=K&&lx<i){++lx;continue;}
			if(sumr[rx][ry]-sumr[rx][ly-1]<=K){--rx;continue;}
			ans2=1e9+1;break;
		}ans=min(ans,ans2);
	}printf("%d",ans);
	return 0;
}
```
