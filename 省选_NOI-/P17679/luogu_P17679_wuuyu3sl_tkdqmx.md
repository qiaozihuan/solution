$k\leq 10^9$ 考虑矩阵加速 DP，首先通过键盘得出矩阵 $mt1$，$mt1_{i,j}$ 为第 $i$ 和第 $j$ 个小写字母间的距离，用于处理一个单词结尾到后一个单词开头的移动。再处理另一个矩阵 $mt2$，$mt2_{i,j}$ 为所有以第 $i$ 个小写字母为开头，以第 $j$ 个小写字母为结尾的单词词内字母间移动的最小距离和，记 $f_0$ 为转移初始矩阵，元素除 $f_{0,i,0}=0$ 外均为极大值，则转移结束的矩阵为 $f_k=(mt2\times mt1)^{k-1}\times mt2\times f_0$，少乘一个 $mt1$ 是因为第一次可以以任意位置开头，答案为 $\min\{f_{k,i,0}\}$。

::::info[记字符集大小为 $c$，时间复杂度 $O(c^3\log k)$，点此查看代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define chkmin(x,y) (x)=min((x),(y))
const int N=100005,INF=0x3f3f3f3f3f3f3f3f;
struct matrix{
    int a[26][26];
    int* operator[](size_t x){return a[x];}
    matrix(){memset(a,0x3f,sizeof a);}
    friend matrix operator*(matrix a,matrix b){
        matrix res;
        for(int i=0;i<26;i++)
            for(int k=0;k<26;k++)
                for(int j=0;j<26;j++)
                    chkmin(res[i][j],a[i][k]+b[k][j]);
        return res;
    }
}st,tr1,tr2,atr;
int n,k,ans=INF,x[26],y[26];string s[N];
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr),cout.tie(nullptr);
    cin>>n>>k;
    for(int i=1;i<=n;i++)  cin>>s[i];
    for(int i=0;i<3;i++){
        cin>>s[0];string tmp=s[0];
        if(s[0].length()<9)  tmp+=' ';
        if(s[0].length()<8)  cin>>s[0],tmp+=s[0];
        for(int j=0;j<9;j++)
            if(tmp[j]!=' ')
                x[tmp[j]-'a']=i,y[tmp[j]-'a']=j;
    }
    for(int i=0;i<26;i++)
        for(int j=0;j<26;j++)
            tr1[i][j]=abs(x[i]-x[j])+abs(y[i]-y[j]);
    for(int i=1;i<=n;i++){
        int res=0;
        for(int j=1;j<s[i].length();j++){
            int a=s[i][j]-'a',b=s[i][j-1]-'a';
            res+=abs(x[a]-x[b])+abs(y[a]-y[b]);
        }
        chkmin(tr2[s[i][0]-'a'][s[i].back()-'a'],res);
    }
    for(int i=0;i<26;i++)  st[i][0]=0;
    atr=tr2*tr1,st=tr2*st;
    for(int y=k-1;y;y>>=1,atr=atr*atr)
        if(y&1)  st=atr*st;
    for(int i=0;i<26;i++)  chkmin(ans,st[i][0]);
    cout<<ans<<"\n";
}
```
::::
