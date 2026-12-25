$$f_{a,b}=\sum\limits_{i=0}^bC(b,i)C(n-i,a)$$

$$=\sum\limits_{i=0}^b(C(b-1,i)+C(b-1,i-1))C(n-i,a)$$

$$=\sum\limits_{i=0}^bC(b-1,i)C(n-i,a)+\sum\limits_{i=0}^bC(b-1,i-1)C(n-i,a)$$

$$=\sum\limits_{i=0}^{b-1}C(b-1,i)C(n-i,a)+\sum\limits_{i=0}^{b-1}C(b-1,i)C(n-i-1,a)$$

$$=f_{a,b-1}+\sum\limits_{i=0}^{b-1}C(b-1,i)(C(n-i,a)-C(n-i-1,a-1))$$

$$=f_{a,b-1}+\sum\limits_{i=0}^{b-1}C(b-1,i)C(n-i,a)-\sum\limits_{i=0}^{b-1}C(b-1,i)C(n-i-1,a-1)$$

$$=2f_{a,b-1}-\sum\limits_{i=0}^{b-1}C(b-1,i)C(n-i-1,a-1)$$

考虑求 $\sum\limits_{i=0}^{b-1}C(b-1,i)C(n-i-1,a-1)$。

$$\sum\limits_{i=0}^{b-1}C(b-1,i)C(n-i-1,a-1)$$

$$=\sum\limits_{i=0}^{b-1}(C(b,i+1)-C(b-1,i+1))C(n-i-1,a-1)$$

$$=\sum\limits_{i=0}^{b-1}C(b,i+1)C(n-i-1,a-1)-\sum\limits_{i=0}^{b-1}C(b-1,i+1)C(n-i-1,a-1)$$

$$=\sum\limits_{i=1}^bC(b,i)C(n-i,a-1)-\sum\limits_{i=1}^{b-1}C(b-1,i)C(n-i,a-1)$$

$$=(\sum\limits_{i=0}^bC(b,i)C(n-i,a-1)-C(n,a-1))-(\sum\limits_{i=0}^{b-1}C(b-1,i)C(n-i,a-1)-C(n,a-1))$$

$$=\sum\limits_{i=0}^bC(b,i)C(n-i,a-1)-\sum\limits_{i=0}^{b-1}C(b-1,i)C(n-i,a-1)$$

$$=f_{a-1,b}-f_{a-1,b-1}$$

综上

$$f_{a,b}=2f_{a,b-1}-f_{a-1,b}+f_{a-1,b-1}$$

$m^2$ 递推即可。
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=5005,mods=998244353;
int n,m,f[N][N],C[N][N],ny[N],res;
int gets(int a,int b){
    int res=1;
    for(int i=a-b+1;i<=a;i++)res=res*i%mods;
    for(int i=1;i<=b;i++)res=res*ny[i]%mods;
    return res;
}
int pows(int a,int b){
    if(b==0)return 1;
    int res=pows(a,b>>1);
    res=res*res%mods;
    if(b&1)res=res*a%mods;
    return res;
}
signed main(){
    cin>>n>>m;
    for(int i=1;i<=m;i++)ny[i]=pows(i,mods-2);
    for(int i=0;i<=m;i++)C[i][0]=1;
    for(int i=1;i<=m;i++)
        for(int j=1;j<=m;j++)C[i][j]=C[i-1][j-1]+C[i-1][j],C[i][j]%=mods;
    for(int i=0;i<=m;i++){
        for(int j=0;j<=i;j++)f[0][i]+=C[i][j],f[0][i]%=mods;
        f[i][0]=gets(n,i);
    }
    for(int i=1;i<=m;i++){
        for(int j=1;j<=m;j++){
            f[i][j]=2*f[i][j-1]-f[i-1][j]+f[i-1][j-1];
            f[i][j]=(f[i][j]%mods+mods)%mods;
            res^=f[i][j];
        }
    }
    cout<<res;
}
```
