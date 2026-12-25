像这种求公共什么玩意的好像基本都是 DP……
### 思路

如上，我们可以~~大胆猜测~~得出这题是 DP。
设 $f_{i,j,k}$ 表示第一个字符串前 $i$ 个、第二个字符串前 $j$ 个、第三个字符串前 $k$ 个字符中**不重复**的字串数量。  
可以得到一个特殊的转移：当 $a_i = b_j = c_k$ 时，当前的子串数量就是本来的所有公共子串加上在每一个后面再接一个当前字符，再加上这个字符本身，即 $f_{i,j,k} = f_{i-1,j-1,k-1} \times 2 + 1$。但此时如果这个字符在三个字符串中都出现过就会产生重复，因此我们预处理出**每个位置上**的字符在前面最后一次出现的位置，记为 $lsta_i$、$lstb$、$lstc$，则重复的内容就是 $f_{lsta_i-1,lstb_j-1,lstc_k-1} + 1$，因为这一部分字串后已经接过这个字符了，再加上它本身就是上式。  
其它情况下就是继承上一个状态，但是要用到容斥，贴一张韦恩图：
![](https://cdn.luogu.com.cn/upload/image_hosting/bibwr3hu.png)
所以可以得到一个很长的~~弑子~~式子，直接看代码吧。

---

## [CODE](https://www.luogu.com.cn/record/180612785)

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 105,M = 30;
int n,m,s,f[N][N][N],lsta[N],lstb[N],lstc[N];
char a[N],b[N],c[N];
signed main(){
	cin >> (a + 1) >> (b + 1) >> (c + 1);
	n = strlen(a + 1);
	m = strlen(b + 1);
	s = strlen(c + 1);
	for(int i = 1;i <= n;i++){
		for(int j = i - 1;j;j--){
			if(a[i] == a[j]){
				lsta[i] = j;
				break;
			}
		}
	}
	for(int i = 1;i <= m;i++){
		for(int j = i - 1;j;j--){
			if(b[i] == b[j]){
				lstb[i] = j;
				break;
			}
		}
	}
	for(int i = 1;i <= s;i++){
		for(int j = i - 1;j;j--){
			if(c[i] == c[j]){
				lstc[i] = j;
				break;
			}
		}
	}//如上是预处理lst
	for(int i = 1;i <= n;i++){
		for(int j = 1;j <= m;j++){
			for(int k = 1;k <= s;k++){
				if(a[i] == b[j] && b[j] == c[k]){
					f[i][j][k] = 2 * f[i - 1][j - 1][k - 1] + 1; //特殊转移
					if(lsta[i] && lstb[j] && lstc[k]){
						f[i][j][k] -= f[lsta[i] - 1][lstb[j] - 1][lstc[k] - 1] + 1; //去重
					} 
				}
				else{
					f[i][j][k] = f[i - 1][j][k] + f[i][j - 1][k] + f[i][j][k - 1]
					 - f[i - 1][j - 1][k] - f[i - 1][j][k - 1] - f[i][j - 1][k - 1]
					 + f[i - 1][j - 1][k - 1]; //继承
				}
			}
		}
	}
	cout << f[n][m][s];
	return 0;
} 
```
