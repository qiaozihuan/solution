题意明确，不再赘述。弱化版：[P3193](https://www.luogu.com.cn/problem/P3193)。

该题没什么好的组合计数方法，考虑 DP。

由于是字符串匹配，考虑这么定义状态：$f_{i,j}$ 表示考虑前 $i$ 个字符，已经匹配了模式串的前 $j$ 个字符的方案数。

但是这样无法处理恰好匹配两次的限制，考虑加一维 $k=0,1,2$ 表示已经匹配模式串的次数。

接下来考虑转移：令原来匹配了 $x$ 个模式串字符加上字符 $y$ 后能匹配 $w_{x,y}$ 个。该数组可用 KMP 求，但由于模式串很短可以直接暴力。

于是有如下转移方程（$c$ 为枚举的下一个字符）：
$$f_{i+1,w_{j,c},k+[w_{j,c}=m]}\gets f_{i,j,k}$$
其中 $[...]$ 为 Iverson 括号。

由于 $n\le 10^9$，应使用矩阵乘法优化。把 $j,k$ 压成一维，作为矩阵的下标。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int N=105,mod=998244353;
int n,m,w[N][N],q=10,r,z;
string s;
struct mat{ // 矩阵（以前的代码改过来的，所以虽然循环从 0 开始，但状态 0 没用）
	int a[N][N];
	mat(){ // 矩阵构造
		for(int i=0;i<=z;i++){
			for(int j=0;j<=z;j++){
				a[i][j]=0;
			}
		}
	}
	mat operator*(mat b){ // 矩阵乘
		mat c;
		for(int i=0;i<=z;i++){
			for(int j=0;j<=z;j++){
				for(int k=0;k<=z;k++){
					(c.a[i][j]+=(a[i][k]*b.a[k][j])%mod)%=mod;
				}
			}
		}
		return c;
	}
}a,e;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>s>>n;
    m=s.size();
    z=m+m+m+3;
    s=' '+s;
    // 获取 w 数组
    for(int i=0;i<=m;i++){ // 枚举当前能匹配几个字符
    	for(int j=0;j<=25;j++){ // 枚举下一个字符
    		string k=s.substr(0,i+1)+char(97+j);
    		for(int p=i+1;p>0;p--){ // 求出现在能匹配几个
    			if(s.substr(1,p)==k.substr(i-p+2,p)){
    				w[i][j]=p;
    				break;
				}
			}
		}
	}
  // 制作转移矩阵
	for(int i=1;i<=m;i++){ // 考虑匹配 0 次的状态的转移，下面两个循环同理
		for(int k=0;k<=25;k++){
			if(w[i-1][k]!=m){ // 没匹配完，不更新匹配次数
				(a.a[i][w[i-1][k]+1]+=1)%=mod;
			}else{ // 匹配完了，更新匹配次数
				(a.a[i][m+m+1]+=1)%=mod;
			}
		}
	}
	for(int i=m+1;i<=m+m+1;i++){
		for(int k=0;k<=25;k++){
			if(w[i-m-1][k]!=m){
				(a.a[i][w[i-m-1][k]+1+m]+=1)%=mod;
			}else{
				(a.a[i][m+m+m+2]+=1)%=mod;
			}
		}
	}
	for(int i=m+m+2;i<=m+m+m+2;i++){
		for(int k=0;k<=25;k++){
			if(w[i-m-m-2][k]!=m){ // 最多只能匹配 2 次
				(a.a[i][w[i-m-m-2][k]+2+m+m]+=1)%=mod;
			}
		}
	}
	for(int i=0;i<=z;i++){ // 单位矩阵
		e.a[i][i]=1;
	}
	while(n){ // 快速幂
		if(n&1) e=e*a;
		a=a*a;
		n>>=1;
	}
	for(int i=0;i<=m;i++){ // 最后只从匹配 2 次的状态取
		r+=e.a[1][m+m+2+i]; // 这里没有使用初始状态矩阵，由于初始是匹配 0 次 0 个字符（即状态 1），因此取 1 转移到该状态的方案数即可。
		r%=mod;
	}
	cout<<r;
    return 0;
}
```
:::
