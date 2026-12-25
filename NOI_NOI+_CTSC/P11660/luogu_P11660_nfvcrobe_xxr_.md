## P11660题解：
### 思路：
首先观察到 $B$ 很小，因此不难想到是否能通过对 $B$ 预处理来入手，我们考虑分块。

分块散块很好写，就是暴力，难在整块上。

因为 $\lfloor \frac{x+a}{b} \rfloor$ 其实等于 $\lfloor \frac{a}{b} \rfloor+ \lfloor \frac{x}{b} \rfloor+[b\leq x \bmod b+a \bmod b]$。

所以如果要满足 $f(x)=f(y)$ 必要的条件就是满足 $|\lfloor \frac{x}{b}\rfloor -\lfloor \frac{y}{b}\rfloor|\leq 1$。

下面对这个式子进行分类讨论:

首先，我们令 $c=\lfloor \frac{x}{b}\rfloor -\lfloor \frac{y}{b} \rfloor$，令 $t=a \bmod b$。
- 如果 $c=0$ 那么说明，$x \bmod b+t<b∧y \bmod b+t<b$ 或者 $b\leq x \bmod b+t∧b\leq y \bmod b+t$。也就是说 $t<\min(b-x \bmod b，b-y \bmod b)$ 或者 $\max(b-x \bmod b,b- y\bmod b)\leq t$。
- 如果 $c=1$ 那么说明，$\lfloor \frac{x}{b} \rfloor> \lfloor \frac{y}{b} \rfloor$ 的，且差值是1，那么这个时候，如果想让两者相同，需要保证 $x \bmod b+t<b∧b\leq y \bmod b+t$ 这样才能让 $f(x)$ 的值与 $f(y)$ 的值相同。那么也就是说 $t<b-x \bmod b∧b-y \bmod b\leq t$ 也就是 $b-y \bmod b\leq t<b-x \bmod b$。
- 如果 $c=-1$ 就是和第二种情况反过来，也就是 $b-x \bmod b\leq t<b-y \bmod b$ 这里不再复述了。

然后分析完我们发现，所有 $t$ 的取值都是一段连续的区间，这不难让我们想到可以使用差分来预处理，由于 $B$ 的值很小，我们可以预处理 $f_{i,j,k}$ 表示第 $i$ 个块当 $b=j$ 时 $a \equiv k \pmod b$ 时的答案，由于每次只需要考虑和前一个的大小关系，且区间加可以使用差分数组，因此总时间复杂度是 $O((n+q)B)$ 的，空间亦然。
### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(i,l,r) for(int i=l;i<=r;++i)
#define pre(i,l,r) for(int i=l;i>=r;--i)
const int N=1e5+5;
const int K=450;
int f[K][505][505],a[N],n,q;
int lk[N],rk[N],bel[N]; 
int32_t main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	/*
	https://www.luogu.com.cn/paste/hm0cmym8  
	*/
	cin>>n>>q;
	rep(i,1,n) cin>>a[i];
	rep(i,1,n){
		bel[i]=(i-1)/K+1;
		if(!lk[bel[i]]) lk[bel[i]]=i;
		rk[bel[i]]=i;
	}
	rep(i,1,bel[n]){
		rep(b,1,500){
			rep(j,lk[i]+1,rk[i]){
				//我们令 x=a[j],y=a[j-1]
				//我们令 z=x%b,k=y%b 
				int x=a[j],y=a[j-1];
				int z=x%b,k=y%b,p=x/b-y/b;
				if(!p){
					f[i][b][0]++;
					f[i][b][min(b-z,b-k)]--;
					f[i][b][max(b-z,b-k)]++;
				}
				if(p==1){
					if(b-k<b-z){
						f[i][b][b-k]++;
						f[i][b][b-z]--;
					}
				}
				if(p==-1){
					if(b-z<b-k){
						f[i][b][b-z]++;
						f[i][b][b-k]--;
					}
				}
			}
			rep(j,1,500) f[i][b][j]+=f[i][b][j-1];
		}
	}
	int lst=0;
	rep(i,1,q){
		int ans=0,l,r,x,y;
		cin>>l>>r>>x>>y;
		l^=lst;r^=lst;x^=lst;y^=lst;
		if(bel[l]^bel[r]){
			rep(j,l+1,rk[bel[l]]){
				ans+=((a[j]+x)/y==(a[j-1]+x)/y);
			}
			rep(j,lk[bel[r]]+1,r){
				ans+=((a[j]+x)/y==(a[j-1]+x)/y);
			}
			rep(j,bel[l]+1,bel[r]-1){
				ans+=f[j][y][x%y];
			}
			rep(j,bel[l],bel[r]-1){
				ans+=((a[rk[j]]+x)/y==(a[rk[j]+1]+x)/y);
			}
			//处理两个块中间那两个 
			cout<<ans<<'\n';
			lst=ans;
		}else{
			rep(j,l+1,r){
				ans+=((a[j]+x)/y==(a[j-1]+x)/y);
			}
			cout<<ans<<'\n';
			lst=ans;
		}
	} 
	return 0;
}
//xxr
```
