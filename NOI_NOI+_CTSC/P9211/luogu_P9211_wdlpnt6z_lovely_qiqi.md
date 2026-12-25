## 思路

宝宝题。对于人类来说，这个东西挺难刻画的，但是我们注意到数据范围是固定的，也就是说周期上的变化只有极少数，大多数的周期仍然是完整的，我们考虑这样求出  $l_0$：随机 $T$ 个不同的位置，看它和它的下一个周期中的位置是否相同，显然越多相同的位置 $l_0$ 越对，取最大的即可。

而确定这个 $l_0$ 之后直接贪心地选择每个位置匹配最多的字符即可。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 1000010 
using namespace std;
int l0,l,lm,n,m,mx,sc,tmp,cnt[N];
char s[N],ans[N],ch;
signed main(){
	cin.tie(0),cout.tie(0);
	ios::sync_with_stdio(false);
	cin>>l>>lm>>n>>m>>(s+1);
	srand(time(NULL));mt19937 rnd(rand());
	for(int i=1;i<=lm;i++){
		sc=0;
		for(int j=1;j<=780;j++) tmp=rnd()%(l-i)+1,sc+=(s[tmp]==s[tmp+i]);
		if(sc>mx) mx=sc,l0=i;
	}
	cout<<l0<<"\n";
	for(int i=1;i<=l0;i++){
		for(int j=0;j<=200;j++) cnt[j]=0;
		mx=0;
		for(int j=i;j<=l;j+=l0) if((++cnt[s[j]])>mx) mx=cnt[s[j]],ch=s[j];
		cout<<ch;
	}	
	return 0;
}
```
