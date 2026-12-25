## 思路
考虑一段区间 $(l,r]$ 能不能删掉。   
简单的，我们可以将这段区间 $[l,r]$ 从后往前以此压入一个栈，每次如果栈头可以被我后面删除那么就删，如果最后只剩一个字符，即 $s_l$ 那么这些都可以删掉。  

这个贪心是正确且最优的。正确性显然，如果某一些时刻不删掉一些栈顶，那么就会使得后面删的时候有可能卡在这些没删的点，是不优的。

---
考虑然后怎么样。不难发现此时使用一个 DP 是好做的。

定义 $dp_i$ 为 $[i,n]$ 经过一些列删能删到的最小字典序的字符串。    
于是转移就是对于 $(i,j]$ 能被删除，那么将 $dp_j$ 的第一位**变成** $s_i$。这是因为我 $s_j$ 也是要被删去的。

考虑决策点，不难发现被我弹出的点是可以的，对于早就已经弹出的点，肯定会被一个点进行决策，如果被用上那我也能用上，否则注定不优用了也不优。   
如果不存在能删去的就在 $dp_{i+1}$ 后面直接加上 $s_i$。   

显然一个点只能被弹出一次，所以此时的复杂度瓶颈在于如何存储并进行比较。

---
对于比较，我们可以使用二分哈希。   
对于存储，因为我们是在之前的基础上修改的，所以直接存一个数组记录一下就行。

```cpp

#include <bits/stdc++.h>
#define SACRIFICING using
#define THE namespace
#define ROOK std
SACRIFICING THE ROOK;
typedef unsigned long long ll;
const ll bas=747917;
const ll mod=1e9+7;
int n,k;
bool mp[29][29];
ll pw[500009];
string s;
char cs[500009];
ll hs[500009];
stack<int>st;
inline ll get(int l,int r){
	return ((hs[r]-pw[r-l]*hs[l]%mod)+mod)%mod;
}
bool check(int x,int y){
	int l=1,r=min(x,y);
	if(get(x-r,x)==get(y-r,y)){
		return x<y;
	}
	while(l<r){
		int mid=(l+r)>>1;
		if(get(x-mid,x)==get(y-mid,y)){
			l=mid+1;
		}else {
            r=mid;
		}
	}
    l--;
	return cs[x-l]<cs[y-l];
}
int main(){
	cin>>k>>n;
	for(int i=1;i<=k;i++){
		for(int j=1;j<=k;j++){
			char c;
			cin>>c;
			mp[i-1][j-1]=c-'0';
		}
	}
	cin>>s;
	s=" "+s;
	pw[0]=1;
	for(int i=1;i<=n;i++){
		pw[i]=pw[i-1]*bas%mod;
	}
	int idx=0;
	for(int i=n;i>=1;i--){
		while(!st.empty()&&mp[s[i]-'a'][cs[st.top()]-'a']){
			if(check(st.top()-1,idx))idx=st.top()-1;
			st.pop();
		}
		cs[++idx]=s[i];
		hs[idx]=hs[idx-1]*bas%mod+s[i];
        hs[idx]%=mod;
		st.push(idx);
	}
	for(int i=idx;i>=1;i--){
		cout<<cs[i];
	}
	return 0;
}

```
:::info[后记]
好问题我为什么没做出来呢。   
好问题我当时想的什么算法啊。   
贪心啊。【说了一些愤怒的话】。
:::
