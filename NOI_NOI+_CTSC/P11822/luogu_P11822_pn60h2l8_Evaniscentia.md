[题目传送门](https://www.luogu.com.cn/problem/P11822)。

## 思路

首先暴力的做法，对于每个右端点 $r$，不断二分找出比上一个区间和更大的最小左端点 $l$，设一个块长 $B$，若 $r-l\le B$，则记忆化，否则暴力遍历，块长小于 $B$ 的块总共遍历 $\mathcal O(nB)$ 次，时间复杂度可做到 $\mathcal O(n\sqrt {n\log n})$，理论上 $B$ 取 $\sqrt{n\log n}$ 最优，不过实测取 $B=20$ 最优。


```cpp
#include <bits/stdc++.h>

#define ll long long
using namespace std;

const ll inf=1.2e10;
const int Maxn=2e5+7; 
const int B=20;
int n;
int a[Maxn];
ll sm[Maxn];

int fval[Maxn][B+5];
ll mp[Maxn][B+5];

int top;
int stk[Maxn];

int main(){	
	scanf("%d",&n);
	for(int i=1;i<=n;i++) scanf("%d",&a[i]);
	sm[0]=inf;
	for(int i=1;i<=n;i++) sm[i]=sm[i-1]+a[i];
	
	for(int i=1;i<=n;i++){
		ll ret=0; int num=0;
		int pos=i; ll now=0;
		top=0;
		
		while(pos>=0){
			int l=0,r=pos,sv=0;
			while(l<=r){
				int mid=l+r>>1;
				ll sums=sm[pos];
				if(mid) sums-=sm[mid-1];
				if(sums>now) l=mid+1,sv=mid;
				else r=mid-1;
			}
			int len=pos-sv+1;
			if(pos-sv<=B and fval[sv][len]){
				ret+=mp[sv][len];
				num+=fval[sv][len];
				break;
			}
			now=sm[pos]-sm[sv-1];
			pos=sv-1;
			stk[++top]=sv;
		}
		reverse(stk+1,stk+top+1);
		stk[top+1]=i+1;
		for(int j=1;j<=top;j++){
			++num; ret=ret+1ll*stk[j+1]*num;
			if(stk[j+1]-stk[j]<=B){
				int len=stk[j+1]-stk[j];
				fval[stk[j]][len]=num;
				mp[stk[j]][len]=ret;	
			}
		}
		
		printf("%lld ",ret);
	}

	return 0;
}

```
