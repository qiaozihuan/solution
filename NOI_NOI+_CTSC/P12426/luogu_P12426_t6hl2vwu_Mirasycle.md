我们很难直接通过独立的 $c_{l,r}$ 得出一些信息，考虑进行类似于差分的操作。

可以我们根本不知道 $c_{l,r}$ 对应的是 `B` `O` `I` 中的哪个数，也就无法直接做差。

首先，根据唯一众数的条件，我们得到 `B` 的出现总次数和第一次还有最后一次出现的位置 $l,r$。**考虑从左到右依次确定 `B`，这样子我们就能得到区间内 `B` 的个数了，方便进行与 $c_{l,r}$ 的比对工作和差分工作。**

首先，由于 `B` 是全局众数，且 `B` 出现在 $[l,r]$ 之内，所以 `B` 是 $[l,r]$ 的唯一众数。

假设从左到右做到了位置 $x$，这个时候我们可以得知 $[l,x)$ 和 $[x,r]$ 中 `B` 的个数，设其分别为 $L,R$。还是考虑进行上述的差分，如果 $L=c_{l,x-1}$，有一个想法就是直接 $cnt_{l,x}-cnt_{l,x-1}$ 来判定 $x$ 是否是 `B`，可惜当区间 $[l,x)$ 内有两个众数的时候，这个想法不成立，可是我们知道第 $l$ 个位置为 `B`，所以只需要再判定一下 $c_{l+1,x}$ 是否是 $L$ 即可。对于 $R=c_{x,r}$ 的时候，同理 check 一下 $c_{x,r-1}$ 就行了。

现在的问题就是如果 $L\neq c_{l,x-1}$ 且 $R\neq c_{x+1,r}$ 的时候怎么办？此时 $[l,x-1]$ 内的众数不是 `B`，假设为 `O`，反过来想，我们只需要判定第 $x$ 个位置不是 `O` 或 `I`，就可以说明其是 `B` 了。比较 $c_{l,x-1}$ 和 $c_{l,x}$ 即可说明第 $x$ 个位置不是 `O`。接下来要验证第 $x$ 个位置不是 `B`，首先区间 $[x+1,r]$ 内的众数必然不是 `O` 了，否则与 `B` 是 $[l,r]$ 的唯一众数矛盾。有两种可能，一种是第 $x$ 个位置不是 `B`，且区间 $[x+1,r]$ 中的众数可能为 `B`，或者第 $x$ 个位置是 `B`，但是 `B` 肯定不是区间 $[x+1,r]$ 中的众数。这两种可能都可以用 $c_{x+1,r-1}$ 与 $c_{x,r}$ 的比较得出。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
using namespace std;
const int maxn=2010; 
int c[maxn][maxn],n; vector<int> vec;
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin>>n;
	for(int l=1;l<=n;l++)
		for(int r=l;r<=n;r++) cin>>c[l][r];
	int L=1,R=n;
	while(c[L+1][n]==c[1][n]) L++;
	while(c[1][R-1]==c[1][n]) R--;
	vec.pb(L);
	for(int i=L+1;i<=R-1;i++){
		int x=vec.size(),y=c[1][n]-x;
		if(c[L][i-1]==x){
			if(c[L][i]==x+1&&c[L+1][i]==x) vec.pb(i);
		}else if(c[i+1][R]==y-1) vec.pb(i);
		else{
			if(c[L][i-1]==c[L][i]&&c[i+1][R-1]==c[i][R]) vec.pb(i);
		}
	}
	if(R!=L) vec.pb(R);
	for(auto z:vec) cout<<z<<" ";
	return 0;
}
```
