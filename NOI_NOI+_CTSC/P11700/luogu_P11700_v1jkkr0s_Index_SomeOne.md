~~场上只想到 50pts 的做法，被巨佬们薄纱了。~~
## 思路
### 50pts
看到 $k\le7$ 首先可以想到状压，设 $dp_{i,j}$，$i$ 表示扫描仪的位置，$j$ 是一个 $\frac{k(k+1)}{2}$ 位的二进制数，表示在扫描范围内的情况。可以很快的得出转移方程 $dp_{i,j}=\sum_{k}dp_{i-1,k}$，枚举可能的新的一列直接更新，转移复杂度为 $O(2^k)$。总复杂度 $O(n2^{\frac{k(k+1)}{2}+k})$。
### 100pts
在 50pts 的 dp 中我们发现斜向的处理很麻烦，而每一斜条在仪器向前移动时会直接移除，所以在同一斜条上的 1 之间的顺序并不重要，于是我们考虑设 $dp_{i,a_1,a_2,a_3,a_4,a_5,a_6,a_7}$ 表示仪器在第 $i$ 列时第 $j$ 个斜条上有 $a_j$ 个 1，转移时枚举新的一列，设新的一列第 $s$ 行的值为 $b_s$，则让 $dp_{i+1,a_2+b_7,a_3+b_6,a_4+b_5,a_5+b_4,a_6+b_3,a_7+b_2,b_1}$ 加上 $dp_{i,a_1,a_2,a_3,a_4,a_5,a_6,a_7}$ 的值。注意在更新前要判断新的情况是否合法，总复杂度 $O(nk!2^k)$。
## AC 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define N 200
#define Mod 1000000007
using namespace std;
int n,k,dp[N+5][8][7][6][5][4][3][2],a[N+5],b1,b2,b3,b4,b5,b6,b7,ans;
int read(){
    int f=1,g=0;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-')f=-1;
        ch=getchar();
    }
    while('0'<=ch&&ch<='9'){
        g=g*10+ch-'0';
        ch=getchar();
    }
    return f*g;
}
void print(int x){
    if(x<0){
        putchar('-');
        x*=-1;
    }
    if(x>9)print(x/10);
    putchar(x%10+'0');
    return;
}
int bcnt(int x){
	int cnt=0;
	while(x)cnt+=x&1,x>>=1ll;
	return cnt;
}
main(){
    n=read(),k=read();
    for(int i=1;i<=n;i++)a[i]=read();
    dp[0][0][0][0][0][0][0][0]=1;
    for(int i=0;i<n;i++)for(int a1=0;a1<=7;a1++)for(int a2=0;a2<=6;a2++)for(int a3=0;a3<=5;a3++)for(int a4=0;a4<=4;a4++)for(int a5=0;a5<=3;a5++)for(int a6=0;a6<=2;a6++)for(int a7=0;a7<=1;a7++){
        if(!dp[i][a1][a2][a3][a4][a5][a6][a7])continue;
        for(int j=0;j<=(1<<k)-1;j++){
            if(a2+a3+a4+a5+a6+a7+bcnt(j)!=a[i+1])continue;
            b1=j&1,b2=(j>>1)&1,b3=(j>>2)&1,b4=(j>>3)&1,b5=(j>>4)&1,b6=(j>>5)&1,b7=(j>>6)&1;
            dp[i+1][a2+b1][a3+b2][a4+b3][a5+b4][a6+b5][a7+b6][b7]=(dp[i+1][a2+b1][a3+b2][a4+b3][a5+b4][a6+b5][a7+b6][b7]+dp[i][a1][a2][a3][a4][a5][a6][a7])%Mod;
        }
    }
    for(int a1=0;a1<=7;a1++)for(int a2=0;a2<=6;a2++)for(int a3=0;a3<=5;a3++)for(int a4=0;a4<=4;a4++)for(int a5=0;a5<=3;a5++)for(int a6=0;a6<=2;a6++)for(int a7=0;a7<=1;a7++)ans=(ans+dp[n][a1][a2][a3][a4][a5][a6][a7])%Mod;
    print(ans);
    return 0;
}
```
