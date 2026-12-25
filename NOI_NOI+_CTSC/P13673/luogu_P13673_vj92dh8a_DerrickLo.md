对于 $n=0$，可以给出如下构造：

```
##.
.##
```

以下认为 $n\neq 0$。我们不考虑已经停了的车横着放的情况（其实本质相同），那么整个停车场就被竖着的车分为了若干块，记 $f_i$ 表示一个 $2\times i$ 的方格填满 $1\times 2$ 的小方格有多少种方法，那么考虑枚举右上角填的是往左还是往下，可得 $f_i=f_{i-1}+f_{i-2}$，即 $f_i$ 为斐波那契数列。那么设停车场被分为了 $m$ 块，每块的长度为 $a_i$，那么需要满足 $m+\sum a_i\le 201$ 且 $\prod f_{a_i}\bmod 10^9+7=n$。

考虑用一对 $(i,j)$ 表示 $i$ 在 $a$ 中出现了 $j$ 次，再设一对 $(i,j)$ 的权值为 $v(i,j)=f_i^j\bmod 10^9+7$，显然需要满足 $(i+1)\times j\le 201$，那么这样所有的 $(i,j)$ 一共有 $801$ 种。我们就是要选出这 $801$ 个 $(i,j)$ 的子集，使得 $v(i,j)$ 的乘积 $\bmod 10^9+7=n$。考虑折半搜索，先随机取出 $B$ 对 $(i,j)$，然后对前 $\dfrac{B}{2}$ 个和后 $\dfrac{B}{2}$ 个分别搜索，最后再合并即可。时间复杂度看起来是 $\mathcal O(2^{\frac{B}{2}})$ 的，但是我们钦定两边 $(i+1)\times j$ 的总和均 $\le 100$，再取 $B=700$ 即可通过。

```cpp
#include<bits/stdc++.h>
#define mod 1000000007
#define int long long 
using namespace std;
mt19937 rnd(time(0));
int n,p[205],tot,a[20005],b[20005],c[20005],B=700;
int o[20005],ans1,ans2,s1,s2,flag,cnt;
char ans[2][205];
struct nd{int x,y;}d[20005];
unordered_map<int,int>mp[2];
int ksm(int a,int b){
	int res=1;
	while(b){
		if(b&1)res=res*a%mod;
		a=a*a%mod,b>>=1;
	}
	return res;
}
void dfs(int l,int r,int sum,int x,int op){
	if(flag)return;
	if(l==r+1){
		if(op<2){
			if(!mp[op][x])mp[op][x]=sum;
			else mp[op][x]=min(mp[op][x],sum);
		}
		if(op==2){
			if(sum==s1&&x==ans1){
				for(int i=1;i<=r;i++)if(o[i]){
					for(int j=1;j<=d[c[i]].y;j++){
						for(int k=1;k<=d[c[i]].x;k++)cnt++,ans[0][cnt]=ans[1][cnt]='.';
						cnt++,ans[0][cnt]=ans[1][cnt]='#';
					}
				}
				flag=1;
			}
		}
		if(op==3){
			if(sum==s2&&x==ans2){
				for(int i=B/2+1;i<=r;i++)if(o[i]){
					for(int j=1;j<=d[c[i]].y;j++){
						for(int k=1;k<=d[c[i]].x;k++)cnt++,ans[0][cnt]=ans[1][cnt]='.';
						cnt++,ans[0][cnt]=ans[1][cnt]='#';
					}
				}
				flag=1;
			}
		}
		return;
	}
	o[l]=0,dfs(l+1,r,sum,x,op);
	if(sum+b[c[l]]<=100)o[l]=1,dfs(l+1,r,sum+b[c[l]],x*a[c[l]]%mod,op);
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n,p[0]=p[1]=1;
	if(!n)cout<<"##.\n.##",exit(0);
	for(int i=2;i<=200;i++)p[i]=(p[i-1]+p[i-2])%mod;
	for(int i=2;i<=200;i++){
		int x=1;
		for(int j=1;j*(i+1)<=201;j++)x=x*p[i]%mod,a[++tot]=x,b[tot]=j*(i+1),d[tot]={i,j};
	}
	for(int i=1;i<=tot;i++)c[i]=i;
	shuffle(c+1,c+tot+1,rnd);
	dfs(1,B/2,0,1,0),dfs(B/2+1,B,0,1,1);
	for(auto v:mp[0])if(v.first){
		int x=n*ksm(v.first,mod-2)%mod;
		if(mp[1][x]){
			ans1=v.first,ans2=x,s1=v.second,s2=mp[1][x];
			flag=0,dfs(1,B/2,0,1,2),flag=0,dfs(B/2+1,B,0,1,3);
			for(int i=1;i<=cnt;i++)cout<<ans[0][i];cout<<"\n";
			for(int i=1;i<=cnt;i++)cout<<ans[1][i];exit(0);
		}
	}
	assert(0);
}
```
