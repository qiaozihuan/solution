赛时莫名奇妙挂了，赛后重构一发过，怎么会是呢。

### 思路

容易发现长度 $L\mid n$ 或 $L\mid m$，证明就考虑把点 $(i,j)$ 染成 $(i+j)\bmod L$，那么合法的条件之一就是每种颜色出现次数相同，如果 $L\nmid n$ 且 $L\nmid m$，则该条件一定不满足。

于是可以枚举 $L$，容易发现模板串要么是 $s_{1,1}s_{1,2}...s_{1,L}$ 要么是 $s_{1,1}s_{2,1}...s_{L,1}$。

考虑如何填，从上往下，从左往右考虑以这个位置为开头，发现优先向右填一定不劣，证明如下：

设当前位置为 $(i,j)$，可以向右边也可以向下，若当前向下，那么设 $(i,j),(i,j+1),...,(i,j+x-1)$ 都是向下填的，$(i,j+x)$ 向右填，则模板串前 $x$ 个字符相同，而且 $s_{i,j+x}s_{i,j+x+1}...s_{i,j+L-1}$ 是模板串的一个 border，于是可以知道 $s_{i,j}s_{i,j+1}...s_{i,j+x-1}$ 是模板串的一个周期，所以模板串全部相同，所以这种情况向右填没有问题。

然后直接填即可，判断能否填可以使用哈希。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
const int B=23,mod=1e9+7;
using namespace std;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,pw[1010],hs[1010][1010],_hs[1010][1010],vis[1010][1010];char mp[1010][1010];
signed main(){
	n=read();m=read();for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) cin>>mp[i][j];
	pw[0]=1;for(int i=1;i<=max(n,m);i++) pw[i]=pw[i-1]*B%mod;for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) hs[i][j]=(hs[i][j-1]*B%mod+mp[i][j])%mod,_hs[i][j]=(_hs[i-1][j]*B%mod+mp[i][j])%mod;
	auto get=[&](int i,int l,int r){return (hs[i][r]-hs[i][l-1]*pw[r-l+1]%mod+mod)%mod;};
	auto _get=[&](int i,int l,int r){return (_hs[r][i]-_hs[l-1][i]*pw[r-l+1]%mod+mod)%mod;};
	auto check=[&](int L,int H){
		for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) vis[i][j]=0;
		for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) if(!vis[i][j]){
			if(j+L-1<=m&&get(i,j,j+L-1)==H){bool flg=0;for(int k=j;k<=j+L-1;k++) flg|=vis[i][k];if(!flg){for(int k=j;k<=j+L-1;k++) vis[i][k]=1;continue;}}
			if(i+L-1<=n&&_get(j,i,i+L-1)==H){bool flg=0;for(int k=i;k<=i+L-1;k++) flg|=vis[k][j];if(!flg){for(int k=i;k<=i+L-1;k++) vis[k][j]=1;continue;}}
			return 0;
		}return 1;
	};
	vector<int>ans;for(int L=1;L<=max(n,m);L++) if(!(n%L)||!(m%L)){
		bool flg=0;if(L<=m) flg|=check(L,get(1,1,L));
		if(L<=n) flg|=check(L,_get(1,1,L));if(flg) ans.push_back(L);
	}cout<<ans.size()<<'\n';for(auto i:ans) cout<<i<<' ';
	return 0;
}
```
