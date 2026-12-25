## 倍增

考虑如果你对一个 $(n,B)$ 求出了答案，那么你对答案进位的地方插一个 $B-1$ 仍然合法，也就是 $(n+1,B)$ 的一组合法解。

这启示我们只需要对 $B$ 找最短的合法数字即可。容易猜测这样的 $n$ 很小（实际上不超过 $9$）。

考虑对一个固定的 $n$ 如何找是否存在合法数字。可以枚举排列 $p$ 和进位集合 $c_i\in\{0,1\}$，也就是：

- $2(a_na_{n-1}\dots a_1)_{(B)}=(a_{p_n}a_{p_{n-1}}\dots a_{p_1})_{(B)}$。
- $a_{p_i}=2a_i+c_{i-1}-Bc_i$。

下面的式子我们可以对每个 $p$ 的环解决，通过迭代大概形式就是 $a_i=ka_i+b$ 的形式，解是唯一的。

这样子做复杂度是 $\mathcal O(n!2^n)$ 的。你发现当 $n\geq 8$ 时你暴力打个表，否则直接跑复杂度就是对的。

实际上直接写也能过。可能是受限于 $\sum B$ 所以跑不满。

另一种更加优秀的解法是对每个环，只有几种情况：

- 接受后面进位并进位给前面；
- 后面没进位，自己也没进位；
- 后面进位，自己没进位；
- 后面没进位，自己进位；

我们目标是把这些环拼起来，通过欧拉回路我们只需要保证 $3,4$ 两种的元素相等即可。这里可以背包。

时间复杂度降为 $\mathcal O(2^n\times poly(n))$。

我写的是上面的暴力。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int MAXN=2e5+5;
vector<int> ans[MAXN];
void solve(int B){
	static int p[15],c[15],a[15],vis[15];
	for(int i=0;i<15;i++) p[i]=c[i]=a[i]=vis[i]=0;
	for(int n=2;;n++){
		for(int i=1;i<=n;i++) p[i]=i;
		do{
			for(int C=0;C<(1<<n-1);C++){
				bool flag=true;
				for(int j=1;j<=n-1;j++) c[j]=(C>>(j-1)&1);
				memset(vis,0,sizeof(vis));
				for(int i=1;i<=n;i++) if(!vis[i]){
					ll k=1,b=0,q=i;
					while(!vis[q]){
						k*=2,b*=2;b+=(c[q-1]-B*c[q]);
						vis[q]=true;q=p[q];
					}
					k--;
					a[i]=(-b)/k;
					if(a[i]<0||a[i]>=B) flag=false;
					while(p[q]!=i){
						a[p[q]]=2*a[q]+c[q-1]-B*c[q];
						q=p[q];
					}
					if(a[i]!=2*a[q]+c[q-1]-B*c[q]) flag=false;
				}
				for(int i=1;i<=n;i++) if(a[i]<0||a[i]>=B||a[i]+a[p[i]]==0) flag=false;
				if(2*a[n]+c[n-1]>=B) flag=false;
				if(flag){
					ans[B].resize(n);
					for(int i=0;i<n;i++) ans[B][i]=a[n-i];
					return;
				}
			}
		}while(next_permutation(p+1,p+n+1));
	}
}
int main(){
	ios::sync_with_stdio(false);
	// freopen("double.in","r",stdin);
	// freopen("double.out","w",stdout);
	int _;cin>>_;
	while(_--){
		int B,n;cin>>n>>B;
		if(ans[B].empty()) solve(B);
		if(n<ans[B].size()) cout<<"-1"<<'\n';
		else if(n==ans[B].size()) for(int i=0;i<n;i++) cout<<ans[B][i]<<" \n"[i==n-1];
		else{
			for(int i=0;i<ans[B].size();i++) if(ans[B][i]*2>=B){
				for(int j=0;j<i;j++) cout<<ans[B][j]<<' ';
				for(int j=1;j<=n-ans[B].size();j++) cout<<B-1<<' ';
				for(int j=i;j<ans[B].size();j++) cout<<ans[B][j]<<' ';
				cout<<'\n';
				break;
			}
		}
	}
}
```
