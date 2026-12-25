可恶的构造。

考虑分奇偶套路。

当 $n$ 是偶数时，放在左边会获得形如 $\displaystyle \frac{x}{2} $ 的贡献，右边有形如 $\displaystyle -\frac{x}{2} $。所以说对于一个数的 $cnt$ 为奇数，无解。否则就两边放一样回文即可。

另一种情况 $n$ 为奇数。对于一个超过 $3$ 的数，可以两边同时放一个。对于 $cnt$ 为 $2$ 的数，两边同时放，所以最终的 $cnt$ 只有 $1$ 或者 $3$。

$1$ 的至多一个，否则无解。没有 $1$ 的话就把 $3$ 再接着拆一次就行了。也就是说，把中间占住，现在剩余的贡献是 $1\sim m,-1\sim -m$。

构造的话可以构造左边选择 $\displaystyle m,m-1,...m-\frac{m}{3}$，右边用 $1+(m-1),2+(m-2),...$ 这样的构造。最后剩下的可以左边选 $\displaystyle 1+(1+\frac{m}{3}),...,x+(x+\frac{m}{3}),...$。右边从小到大选择剩下的刚刚好。

```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;

namespace Firefly{

	int n,k;
	const int N=2e5+10;
	int a[N],cnt[N];
	
	int lpos(int x){
		return n/2+1-x;
	}
	int rpos(int x){
		return n/2+1+x; 
	}
	
	void solve1(){
		int sum=0;
		for(int i=1;i<=k;i++){
			sum+=(cnt[i]==1);
		}
		if(sum>=2){
			cout<<"NO\n";
			return;
		}
		cout<<"YES\n";
		int L=1,R=n;
		memset(a,0,sizeof a);
		for(int i=1;i<=k;i++){
			if(!cnt[i])continue;
			if(cnt[i]%2==0){
				int tmp=0;
				while(cnt[i]--){
					if(!tmp)tmp=1,a[L++]=i;
					else tmp=0,a[R--]=i;
				}
				cnt[i]=0;
			}
			else{
				int x=cnt[i]-3;
				if(cnt[i]!=1){
					cnt[i]=3;
					int tmp=0;
					while(x--){
						if(!tmp)tmp=1,a[L++]=i;
						else tmp=0,a[R--]=i;
					}
				}
			}
		}
		if(sum){
			for(int i=1;i<=k;i++){
				if(cnt[i]!=1)continue;
				cnt[i]=0;
				a[n/2+1]=i;
				break;
			}
		}
		else{
			for(int i=1;i<=k;i++){
				if(cnt[i]==3){
					a[L++]=a[R--]=i;
					a[n/2+1]=i;
					cnt[i]=0;
					break;
				}
			}
		}
		int maxn=R-(n/2+1);
		stack<int>s;
		for(int i=1;i<=k;i++){
			if(cnt[i])s.push(i);
		}
		int now=maxn-1;
		for(int i=1;i<=maxn/3;i++){
			int x=s.top();s.pop();
			a[lpos(i)]=a[lpos(now)]=a[rpos(i+now)]=x;
			now-=2;
		}
		for(int i=1;i<=maxn/3;i++){
			int x=s.top();s.pop();
			a[rpos(i)]=a[rpos(i+maxn/3)]=a[lpos(i*2+maxn/3)]=x;
		}
		for(int i=1;i<=n;i++)cout<<a[i]<<' ';
	}
	void solve2(){
		int L=1,R=n;
		for(int i=1;i<=k;i++){
			if(cnt[i]&1){
				cout<<"NO\n";
				return;
			}
			int tmp=0;
			while(cnt[i]--){
				if(!tmp)tmp=1,a[L++]=i;
				else tmp=0,a[R--]=i;
			}
		}
		cout<<"YES\n";
		for(int i=1;i<=n;i++)cout<<a[i]<<' ';
		cout<<'\n';
		
	}
	
	void main(){
		cin>>n>>k;
		for(int i=1;i<=k;i++)cnt[i]=0;
		for(int i=1;i<=n;i++)cin>>a[i],cnt[a[i]]++;
		if(n==1){
			cout<<"YES\n";
			cout<<1<<'\n';
			return;
		}
		if(n&1)solve1();
		else solve2();
	}
}


signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	int T;cin>>T;
	while(T--)
	Firefly::main();
}
```
