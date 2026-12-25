最终会把所有泡面放到一个桶中，假设我们已经确定了放进的桶，现在只要最小化剩下的面放进这个桶中的操作次数：

- 根据操作方式，我们可以将不同桶的泡面两两配对放入，但有可能泡面总和为奇数，这时要先从目标桶中挪一个出来（通过把目标桶和剩余面中各挪一个到空桶中实现），设 $s$ 为剩下桶的泡面数量之和，答案为 $\lfloor \frac{s+1}{2} \rfloor + s \bmod 2$。
- 但实际上，有可能无法达到两两配对的目标，可能最终配着配着，只剩下一个有泡面的桶，即存在一个桶泡面占剩余泡面数过半。设这个桶有 $x$ 个泡面，在这种情况下答案为 $x$，每次把最大桶和次大桶配对扔到空桶中，等到不存在占剩余泡面数过半的时直接两两配对即可达到。

因为当采用情况二计算时，答案一定不优于情况一，情况一中也是剩余面越少越好，所以我们肯定尽量把泡面最多的桶作为目标桶。这样可能考虑不到奇偶性对答案的影响（比如泡面数为 ```4 4 5 6```，应当选次大的桶而非最大值），把严格次大值也作为可能的目标桶算一遍就好了。

这样就做完了吗？我们的操作是基于能够有两两配对的桶！在桶的总数不到 $3$ 个时，确定完目标桶之后只剩一个桶了怎么配对？对于这种情况另外讨论：

- 桶的总数只有一个，显然不用操作，之后都是两个桶的情况。
- 两个桶个数相等，只用操作单个桶泡面个数次。
- 两个桶个数分别为 $1$ 和 $2$，此时无解。
- 若两个桶的个数都 $\ge 1$，可以操作 $1$ 次，挪出一个新的有 $2$ 个泡面的桶，此时有三个桶了，按一般情况判断即可。
- 两个桶中有 $1$ 个泡面数 $=1$ 的桶，设另一个桶泡面数为 $t$，操作一次，得到两个泡面数为 $2$ 和 $t-1$ 的桶，按上面个数 $\ge 1$ 的情况操作即可。

代码中用 st 表维护了区间最大值和严格次大值。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=3e5+10;
int T,n,q,l,r,ans;
int a[N],s[N];
struct node{
	pair<int,int>mx,mx2;
}f[N][21];
node Max(node x,node y){
	node a={{0,0},{0,0}};
	a.mx=max(x.mx,y.mx);
	a.mx2=max(x.mx2,y.mx2);
	if(min(x.mx,y.mx).first!=a.mx.first)
	  a.mx2=max(a.mx2,min(x.mx,y.mx));
	return a;
}
void init(){
	for(int i=1;i<=n;i++) f[i][0]={{a[i],i},{0,0}};
	int t=log2(n);
	for(int j=1;j<=t;j++)
	  for(int i=1;i+(1<<j)-1<=n;i++)
	  	f[i][j]=Max(f[i][j-1],f[i+(1<<j-1)][j-1]);
}
node qmax(int l,int r){
	if(l>r) return {{0,0},{0,0}};
	int d=log2(r-l+1);
	return Max(f[l][d],f[r-(1<<d)+1][d]);
}
int read(){
	int s=0;
	char c=getchar();
	while(c<'0'||c>'9') c=getchar();
	while(c>='0'&&c<='9') s=(s<<1)+(s<<3)+(c^48),c=getchar();
	return s;
}
int calc(int x,int sum){
	return max(x,(sum+1)/2+sum%2);
}
signed main(){
	cin>>T;
	while(T--){
		n=read(),q=read();
		for(int i=1;i<=n;i++)
		  a[i]=read(),s[i]=s[i-1]+a[i];
		init();
		while(q--){
			l=read(),r=read(),ans=1e16;
			if(l==r){printf("0\n");continue;}
			if(r-l+1>=3){
				node x=qmax(l,r);
				node ep=Max(qmax(l,x.mx.second-1),qmax(x.mx.second+1,r));
				ans=min(ans,calc(ep.mx.first,s[r]-s[l-1]-x.mx.first));
				ans=min(ans,calc(x.mx.first,s[r]-s[l-1]-x.mx2.first));
				printf("%lld\n",ans);
			}
			else{
				int x=a[l],y=a[r],ss=0;
				if(x>y) swap(x,y);
				if(x==y){printf("%lld\n",x);continue;}
				if(x==1&&y==2){printf("-1\n");continue;}
				if(x==1) x++,y--,ss++;
				x--,y--,ss++;int z=2;
				ans=min(ans,calc(max(y,z),y+z));
				ans=min(ans,calc(max(x,z),x+z));
				ans=min(ans,calc(max(x,y),x+y));
				printf("%lld\n",ans+ss);
			}
		}
	}
	return 0;
}
```
