粗略看了一下其他题解好像挺吃操作的，写一下我的做法吧。

类似 AC 自动机地，我们去维护这个匹配到 $S$ 中的第几个字符了。假设下一个字符是 $j$，如果不匹配我们就不断跳 fail 直到下一个字符是 $j$，然后对应走出去即可。

然后我们有可能走到前面去，这个时候又需要回来，大概感受一下这个过程可以设计这样一个 dp：设 $f_i$ 表示当前已经匹配到 $i$ 了，再走若干步走到 $i+1$ 的期望步数是多少。

当 $i\geq 1$ 的时候实际上我们是知道上一个字符的，也就是 $s_i$，转移就是枚举一个 $j$。然后在 AC 自动机上走一步。如果走到 $i+1$ 就不需要再走了，否则需要走回 $i$ 后重新枚举下一个字符。方程左右两边都涉及到 $f_i$，这里解一下方程就行。前面的 $f$ 已经算过了，所以走回 $i$ 的期望步数就是一段 $f$ 的和，前缀和优化一下即可。

但是还有一个小问题是，$f_0$ 我们并不知道上一个字符是谁，所以多设一个 $g_i$ 表示上一个字符是 $i$，匹配到 $s_1$ 的期望步数是多少，这个可以高斯消元，复杂度就是 $O(nm+m^3)$。

~~~cpp
#include<bits/stdc++.h>
using namespace std;
#define M 62
#define N 300005
#define p 998244353
#define ll long long
int to(char x){
    if('a'<=x&&x<='z')return x-'a';
    else if('A'<=x&&x<='Z')return 26+x-'A';
    else return 52+x-'0';
}
ll qpow(ll a,int b){
    ll ans=1;
    for(;b;b>>=1,a=a*a%p)if(b&1)ans=ans*a%p;
    return ans;
}
void upd(ll &x,ll y){(x+=y)%=p;}
int n,c1[N],c2[M][M],fail[N],tr[N][M];
ll a[M][M+1],f[N],g[M];
char s[N];
int main(){
    scanf("%s",s+1);
    n=strlen(s+1);
    for(int i=1;i<=n;i++)c2[to(s[i])][to(i==n?s[1]:s[i+1])]++,c1[to(s[i])]++;
    for(int i=0;i<M;i++)for(int j=0;j<M;j++)c2[i][j]=1ll*c2[i][j]*qpow(c1[i],p-2)%p;
    for(int i=0;i<M;i++){
        a[i][i]++;
        if(i==to(s[1]))continue;
        a[i][M]=1;
        for(int j=0;j<M;j++)upd(a[i][j],p-c2[i][j]);
    }
    for(int i=0;i<M;i++){
        for(int j=i;j<M;j++)if(a[j][i]){
            swap(a[i],a[j]);
            break;
        }
        for(int j=0;j<M;j++)if(j!=i){
            ll t=p-a[j][i]*qpow(a[i][i],p-2)%p;
            for(int k=i;k<=M;k++)
                upd(a[j][k],a[i][k]*t);
        }
    }
    for(int i=0;i<M;i++)g[i]=a[i][M]*qpow(a[i][i],p-2)%p;
    tr[0][to(s[1])]=1;
    for(int i=1;i<n;i++){
        ll step=1;
        tr[i][to(s[i+1])]=i+1;
        fail[i+1]=tr[fail[i]][to(s[i+1])];
        for(int j=0;j<M;j++)if(j!=to(s[i+1])){
            tr[i][j]=tr[fail[i]][j];
            if(tr[i][j]==0)upd(step,c2[to(s[i])][j]*(f[i-1]+g[j]));
            else upd(step,c2[to(s[i])][j]*(f[i-1]-f[tr[i][j]-1]+p));
        }
        f[i]=step*qpow(c2[to(s[i])][to(s[i+1])],p-2)%p;
        upd(f[i],f[i-1]);
    }
    printf("%lld\n",(f[n-1]+1)%p);
}
~~~
