## 题解：P17581 [JAG 2026 Summer Camp #3] Forbidden Word

本文中的禁用词均使用【数据删除】代替。

---

### 题目大意

给你一个【数据删除】和模式串，文本串可以在每相同个字符位置处换行，求模式串是否出现，包括横着和竖着。

### 思路

首先考虑行中出现【数据删除】的情况，很显然可以使用 kmp 求出【数据删除】在文本串中出现的位置。我们定义 $vis[l]$ 为 $l$ 及以后最早的匹配起点，没有记作 $n$。然后直接枚举宽度 $d \in [m,n]$ 即可因为 $d$ 太小的时候，一行内放不下【数据删除】。然后枚举每一行的行首，如果【数据删除】匹配的位置的末尾在这一行，那么直接标记会出现【数据删除】，然后跳出循环就好。这一段的复杂度是 $\sum_{d=m}^{n} ⌈n/d⌉$，大概也就是 $O(n \log n)$。

接下来考虑一列中出现【数据删除】的情况。我们可以建立一个 bitset 记录这一位是不是某个字符，然后枚举 $d \in [1,\frac{n-1}{m-1}]$ 因为如果行宽太大，根本竖着放不下【数据删除】。固定行宽之后，如果横向已满足，直接退出，反之则往下依次查找每一个块。对于一个块，取目标字符串的首位作为起点，后续每个字符都对应位移了一定的位置，将目标字符串的 bit 位移后取交集，只要存在一个位置不为 0，说明存在一种合法的起点和对应的位移方案满足条件，这时候需要记录答案。

::::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
const int N=2e5+5,W=N/64+5;
int T,n,m,ans[N],kmp[N],vis[N];
ull bit[26][W];
string a,b;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n>>m>>a>>b;
		a=" "+a,b=" "+b;
		for(int i=0;i<=n;i++) ans[i]=0;
		if(m==1){
			bool flag=0;
			for(int i=1;i<=n;i++){
				if(a[i]==b[1]){
					flag=1;
					break;
				}
			}
			for(int i=1;i<=n;i++) cout<<flag;
			cout<<'\n';
			continue;
		}
		int j=0;
		for(int i=2;i<=m;i++){
			while(j&&b[j+1]!=b[i]) j=kmp[j];
			if(b[j+1]==b[i]) j++;
			kmp[i]=j;
		}
		for(int i=0;i<=n;i++) vis[i]=n;
		j=0;
		for(int i=1;i<=n;i++){
			while(j&&b[j+1]!=a[i]) j=kmp[j];
			if(b[j+1]==a[i]) j++;
			if(j==m){
				int st=i-m+1;
				vis[st-1]=st-1;
				j=kmp[j];
			}
		}
		for(int i=n-1;i>=0;i--) vis[i]=min(vis[i],vis[i+1]);
		for(int d=m;d<=n;d++){
			for(int l=0;l<n;l+=d){
				if(vis[l]+m<=min(l+d,n)){
					ans[d]=1;
					break;
				}
			}
		}
		int w=(n+63)/64;
		for(int i=0;i<26;i++) memset(bit[i],0,sizeof(ull)*(w+2));
		for(int i=0;i<n;i++) bit[a[i+1]-'a'][i>>6]|=1ull<<(i&63);
		for(int d=1;(m-1)*d<n;d++){
			if(ans[d]) continue;
			int cnt=n-(m-1)*d;
			for(int blk=0;blk*64<cnt;blk++){
				ull cur=bit[b[1]-'a'][blk];
				for(int k=1;k<m&&cur;k++){
					int sh=k*d,at=blk+(sh>>6),rm=sh&63;
					ull v=bit[b[k+1]-'a'][at]>>rm;
					if(rm) v|=bit[b[k+1]-'a'][at+1]<<(64-rm);
					cur&=v;
				}
				if(blk*64+64>cnt) cur&=(1ull<<(cnt-blk*64))-1;
				if(cur){
					ans[d]=1;
					break;
				}
			}
		}
		for(int i=1;i<=n;i++) cout<<ans[i];
		cout<<'\n';
	}
	return 0;
}
```
