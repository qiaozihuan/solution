提供一个好想又好写的思路。

首先观察到，任意长度 $\ge 4$ 的段都可以变成 $0/1$，那么一个串能由 $[1,i]$ 的部分操作得到，也一定能由 $[1,i+3]$ 的部分得到。

于是我们这样去刻画一个合法方案：能操作出它的最短前缀为 $[1,i]$、$[1,i+1],[1,i+2]$ 是否也能操作出它。这样就容易 dp 了。
```cpp
#include <bits/stdc++.h>
using namespace std;
const int mod = 998244353;
const int biao[15] = {0, 1, 1, 0, 0, 0, 0, -1, 1, -1, -1, 0, -1, 0};

int TAT;

int n, s[200002];
bool pd0[200002][4], pd1[200002][4];

int f[200002][4];
int yes[200012];

int main(){
	
	scanf("%d",&TAT);
	
	while(TAT--){
		
		scanf("%d",&n);
		for(int i=1;i<=n;i++){
			char ch = getchar();
			if(ch != '0' && ch != '1') ch = getchar();
			s[i] = ch - '0';
		}
		for(int i=1;i<=n;i++){
			for(int o=0;o<=3;o++) {
				pd0[i][o] = 0, pd1[i][o] = 0;
			}
			int b;
			b = biao[s[i]];
			pd0[i][0] = (b == 0 || b == -1), pd1[i][0] = (b == 1 || b == -1);
			if(i > 1){
				b = biao[2+s[i]+s[i-1]*2];
				pd0[i][1] = (b == 0 || b == -1), pd1[i][1] = (b == 1 || b == -1);
			}
			if(i > 2){
				b = biao[6+s[i]+s[i-1]*2+s[i-2]*4];
				pd0[i][2] = (b == 0 || b == -1), pd1[i][2] = (b == 1 || b == -1);
			}
			if(i > 3){
				pd0[i][3] = 1, pd1[i][3] = 1;
			}
		}
		
		for(int i=0;i<=n;i++) for(int o=0;o<=3;o++) f[i][o] = 0;
		f[0][0] = 1;
		for(int i=0;i<=n-1;i++){
			for(int o=0;o<=3;o++){
				for(int j=i+1;j<=i+10;j++) yes[j] = 0;
				for(int j=-1;j<=1;j++){
					bool have;
					if(j == -1) have = 1;
					else have = (o >> j) & 1;
					if(have){
						for(int p=i+j+2;p<=min(n,i+10);p++){
							yes[p] = yes[p] || p-(i+j+1)-1 >= 4 || pd0[p][p-(i+j+1)-1];
						}
					}
				}
				for(int p=i+1;p<=n;p++){
					if(yes[p]){
						f[p][yes[p+1]+yes[p+2]*2] = (f[p][yes[p+1]+yes[p+2]*2] + f[i][o]) % mod;
						break;
					}
				}
				for(int j=i+1;j<=i+10;j++) yes[j] = 0;
				for(int j=-1;j<=1;j++){
					bool have;
					if(j == -1) have = 1;
					else have = (o >> j) & 1;
					if(have){
						for(int p=i+j+2;p<=min(n,i+10);p++){
							yes[p] = yes[p] || p-(i+j+1)-1 >= 4 || pd1[p][p-(i+j+1)-1];
						}
					}
				}
				for(int p=i+1;p<=n;p++){
					if(yes[p]){
						f[p][yes[p+1]+yes[p+2]*2] = (f[p][yes[p+1]+yes[p+2]*2] + f[i][o]) % mod;
						break;
					}
				}
			}
		}
		
		int Ans = f[n][0];
		if(n >= 1) Ans = (1ll * Ans + f[n-1][1]) % mod;
		if(n >= 2) Ans = (1ll * Ans + f[n-2][2] + f[n-2][3]) % mod;
		for(int i=n-3;i>=1;i--) Ans = (1ll * Ans + f[i][0] + f[i][1] + f[i][2] + f[i][3]) % mod;
		printf("%d\n",Ans);
	}
	
	return 0;
}
```
