首先我们可以定义 dp 状态 $f_{i,S,x,P}\leftarrow 0/1$，

表示从低往高第 $i$ 位，前 $i$ 位数字和为 $S$，乘 $D$ 之后向第 $i+1$ 位进位进了 $x$，前 $i$ 位乘 $D$ 之后数字和为 $P$ 是否可行。

我们考虑优化空间复杂度，发现式子右边只是一个 bool 变量，考虑将  $P$ 移到式子右边维护，$f_{i,S,x}\leftarrow P$。

我们枚举从低到高第 $i$ 位，数字和为 $s$，乘 $D$ 之后第 $i$ 位给第 $i+1$ 位的进位是 $j$，第 $i+1$ 位上填的数是 $x$，

乘 $D$ 后的数 $res \leftarrow x\times D + j$，进位是  $Px \leftarrow \left\lfloor\dfrac{res}{10}\right\rfloor$，第 $i+1$ 位的数值是 $Py \equiv res \pmod {10}(0\le Py\le 9)$，

可以列出转移方程：

$f(i+1,s+x,Px,P+Py)\leftarrow f(i+1,s+x,Px,P+Py)$ $or$ $f(i,s,j,P)$

发现最后一位统一加上 $Py$ 的操作可以用 bitset 的右移优化。

然后再计算方案，

我们先枚举 乘 $D$ 之后第 $K$ 位给第 $K+1$ 位的进位 $val$，然后从 第 $K$ 位开始构造方案，

枚举第 $i$ 位，给第 $i+1$ 位进位 $val$，枚举第 $i-1$ 位的进位 $j$ 以及第 $i$ 位填的数 $x$ 判断是否合法即可，详细见代码。

注意第 $K$ 位不可以填 $0$。

附上代码：


```cpp
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 1e2 + 10;
const int MR = 1e3 + 10;
//f[i][S][j][P]=0/1
//f[i][S][j]=P
//bitset，f[i][S][j]表示第i位数字和为S,第i-1位进位为j，乘D的数字和的可能值 
int K,S,P,D;
int ans[MAXN];
bitset<MR>f[MAXN][MR][10];
int calc(int pos,int val){//枚举第pos个位置，上一个位置进了val次位 
	FL(x,(pos==K),9){
		FL(j,0,9){
			int res=x*D+j,px=res%10;
			if(S-x<0||P-px<0||res/10!=val||!f[pos-1][S-x][j][P-px]) continue;
			ans[pos]=x,S-=x,P-=px;
			return j;
		}
	}
}
int main(){
	scanf("%d%d%d%d",&K,&S,&P,&D);
	f[0][0][0][0]=1;
	FL(i,0,K-1){//从低位往高位进位 
		FL(s,0,i*9){//数字和 
			FL(j,0,9){//前一位的进位 
				FL(x,(i==K-1),9){//第i+1位填的数字 
					int res=x*D+j;
					f[i+1][s+x][res/10]|=(f[i][s][j]<<(res%10));//集体加上res%10（乘D之后这一位的值） 
				}
			}
		}
	}
	bool fg=0;
	FL(val,0,9){//枚举首位*D进了多少次到第K+1位 
		if(P>=val&&f[K][S][val][P-val]){
			P-=val,fg=1;
			FR(i,K,1) val=calc(i,val);
			break;
		}
	}
	if(!fg) puts("-1");
	else FR(i,K,1) printf("%d",ans[i]);
} 
```
