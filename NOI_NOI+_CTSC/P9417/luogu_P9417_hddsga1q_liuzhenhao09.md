首先枚举长度，通过简单数学知识可得 $len \mid n$ 或 $len \mid m$。

其次枚举第一个格子上的模板是横着的还是竖着的，这样只有两种可能。

然后枚举每个点，判断能否横着竖着放。如果都不行则返回此长度无解，如果都行就选择横着的放，否则就选择能放的那个放。事实证明这是个真理。

然后直接双哈希判一下字符串，树状数组判一下模板是否交叉。

复杂度 $O(nm\operatorname{d}(n)\log n)$。

（随便胡的，没想到和标程一个道理，比某些爆搜做法靠谱。）

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int base = 1e8 + 7,MOD1 = 1e9 + 7,MOD2 = 998244353;
int n,m,tot = 0;
bool flag;
int ans[1000010];
int faca[1000010],facb[1000010],hsh1a[1010][1010],hsh1b[1010][1010],hsh2a[1010][1010],hsh2b[1010][1010];
int bit[1010][1010];
int LSB(int i){
	return i & (-i);
}
void upd(int i,int j,int k){
	while(j <= m){
		bit[i][j] += k;
		j += LSB(j);
	}
}
int psq(int i,int j){
	int res = 0;
	while(j){
		res += bit[i][j];
		j -= LSB(j);
	}
	return res;
}
int rowa(int i,int l,int r){
	return (hsh1a[i][r] - hsh1a[i][l - 1] * faca[r - l + 1] % MOD1 + MOD1) % MOD1;
}
int rowb(int i,int l,int r){
	return (hsh1b[i][r] - hsh1b[i][l - 1] * facb[r - l + 1] % MOD2 + MOD2) % MOD2;
}
int cola(int i,int l,int r){
	return (hsh2a[r][i] - hsh2a[l - 1][i] * faca[r - l + 1] % MOD1 + MOD1) % MOD1;
}
int colb(int i,int l,int r){
	return (hsh2b[r][i] - hsh2b[l - 1][i] * facb[r - l + 1] % MOD2 + MOD2) % MOD2;
}
char a[1010][1010];
bool vis[1010][1010];
bool get(int len,int xa,int xb){
	for(int i = 1; i <= n; i++) for(int j = 1; j <= m; j++) vis[i][j] = 0,bit[i][j] = 0;
	for(int i = 1; i <= n; i++){
		for(int j = 1; j <= m; j++){
			if(!vis[i][j]){
				int valra = -1,valrb = -1,valca = -1,valcb = -1;
				if(j + len - 1 <= m && psq(i,j + len - 1) - psq(i,j - 1) == 0){
					valra = rowa(i,j,j + len - 1);
					valrb = rowb(i,j,j + len - 1);
				}
				if(i + len - 1 <= n){
					valca = cola(j,i,i + len - 1);
					valcb = colb(j,i,i + len - 1);
				}
				if((valra != xa || valrb != xb) && (valca != xa || valcb != xb)) return 0;
				if(valra == xa && valrb == xb){
					for(int x = 1; x <= len; x++) vis[i][j + x - 1] = 1,upd(i,j + x - 1,1);
				}
				if(valca == xa && valcb == xb && (valra != xa || valrb != xb)){
					for(int x = 1; x <= len; x++) vis[i + x - 1][j] = 1,upd(i + x - 1,j,1);
				}
			}
		}
	}
}
bool check(int len){
	if(flag) return 1;
	if(get(len,rowa(1,1,len),rowb(1,1,len)) || get(len,cola(1,1,len),colb(1,1,len))) return 1;
	else return 0;
}
signed main(){
	scanf("%lld %lld",&n,&m);
	flag = 1;
	char c = 'A';
	for(int i = 1; i <= n; i++){
		string s;
		cin>>s;
		for(int j = 1; j <= m; j++){
			a[i][j] = s[j - 1];
			if(c == 'A') c = a[i][j];
			else if(c != a[i][j]) flag = 0;
		}
	}
	faca[0] = 1,facb[0] = 1;
	for(int i = 1; i <= n * m; i++){
		faca[i] = (faca[i - 1] * base) % MOD1;
		facb[i] = (facb[i - 1] * base) % MOD2;
	}
	for(int i = 1; i <= n; i++){
		hsh1a[i][0] = hsh1b[i][0] = 0;
		for(int j = 1; j <= m; j++){
			hsh1a[i][j] = (hsh1a[i][j - 1] * base + (a[i][j] - 'a' + 1)) % MOD1;
			hsh1b[i][j] = (hsh1b[i][j - 1] * base + (a[i][j] - 'a' + 1)) % MOD2;
		}
	}
	for(int i = 1; i <= m; i++){
		hsh2a[0][i] = hsh2b[0][i] = 0;
		for(int j = 1; j <= n; j++){
			hsh2a[j][i] = (hsh2a[j - 1][i] * base + (a[j][i] - 'a' + 1)) % MOD1;
			hsh2b[j][i] = (hsh2b[j - 1][i] * base + (a[j][i] - 'a' + 1)) % MOD2;
 		}
	}
	for(int i = 1; i <= max(n,m); i++){
		if(n % i == 0 || m % i == 0){
			if(check(i)) ans[++tot] = i;
		}
	}
	printf("%lld\n",tot);
	for(int i = 1; i <= tot; i++) printf("%lld ",ans[i]);
	return 0;
} 
```
