# Solution

对于每个居民定义状态 $x_i$，如果它被分到了第一个派对则 $x_i=0$，否则 $x_i=1$。

用 $x_{u} \oplus x_v$ 刻画 $u$ 和 $v$ 是否在同一个派对中。如果要每个人都被选中，需要满足

$$
\bigoplus_{(u,v) \in G} (x_u \oplus x_v) = \deg_u \bmod 2
$$

这个异或方程必定有解。选中的任意多个方程，如果左边异或能把所有元都消去，右边还有 $1$，则有奇数个“奇度数”的点。每个奇度数的点要选奇数个邻居在集合中，偶度数点要选偶数个邻居在集合中，这会导致集合的导出子图的总度数为奇数，显然是不可能的。

随便高斯消元解一个就行了，复杂度 $O(\dfrac{n^3}{w})$。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=200+10;
int n,x[MAXN];
bitset<MAXN> st[MAXN]; 
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) {
		int c;
		cin>>c;
		ffor(j,1,c) {
			int k;
			cin>>k;
			st[i][k]=1;
		}
		st[i][i]=c&1,st[i][n+1]=c&1;
	}
	int tpos=1;
	ffor(i,1,n) {
		if(!st[tpos][i]) {
			ffor(j,tpos+1,n) if(st[j][i]) {
				swap(st[tpos],st[j]);
				break ;
			}
		}
		ffor(j,tpos+1,n) if(st[j][i]) st[j]^=st[tpos];
		if(st[tpos][i]) tpos++;
	}
	roff(i,n,1) if(st[i].count()) {
		int fst=-1,tmp=st[i][n+1];
		ffor(j,1,n) if(st[i][j]) {
			if(fst==-1) fst=j;
			else tmp^=x[j];	
		}
		x[fst]=tmp;
	}
	int sum=0;
	ffor(i,1,n) sum+=x[i];
	cout<<sum<<'\n';
	ffor(i,1,n) if(x[i]) cout<<i<<' ';
	return 0;
}
```
