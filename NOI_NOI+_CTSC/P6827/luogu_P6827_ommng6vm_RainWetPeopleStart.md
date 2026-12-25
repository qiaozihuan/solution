下设 $m=\max len(a)$，$|k|=len(k)$。

因为 $v$ 是非负的，我们的匹配策略相当于能匹配就匹配。

因为原题匹配的性质，可以预处理 $to_{i,j},val_{i,j}$ 表示从位置 $i$ 出发匹配第 $j$ 个串最后匹配到的位置和收益。

注意不需要考虑没匹配完的情况，因为此时跳转后就不能跳下一次了。

求出了 $to$ 和 $val$ 后，我们就可以设计一个 DP 来计算答案了。

$f_i$ 表示当前没有正在匹配的串，匹配完 $1\sim i$ 的最大收益。

转移就是枚举 $j$ 直接跳到 $to_{i,j}$，答案为 $f_{|k|}$。这部分复杂度为 $O(n|k|)$。

接下来是 $to$ 和 $val$ 的求取。

如果暴力匹配只能做到 $O(n|k|^2)$ 的复杂度。

如果我们预处理 $nxt_{i,0/1}$ 表示位置 $i$ 之后的下一个 0/1（`(`/`)`） 的位置，则此时我们可以 $O(1)$ 找到下一个被匹配的位置，可以做到 $O(nm|k|)$ 的复杂度。

尝试推广这一做法，使用分块，设块长为 $B$，我们用 $nxt$ 预处理一个 $suf_{i,s}$ 表示从 $i$ 出发匹配一个长为 $B$ 的括号串 $s$ 最后匹配到的位置。

这样一次就可以匹配 $B$ 步，只有不超过 $B$ 的部分要暴力匹配，匹配次数 $O(\dfrac{m}{B}+B)$。

总复杂度 $O(|k|2^BB+|k|n(\dfrac{m}{B}+B))$，取 $B=\log n$ 可得复杂度为 $O(|k|n\log n+\dfrac{|k|nm}{\log n})$，可以通过。

```
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define mk make_pair
#define ll long long
#define uint unsigned int
using namespace std;
const int N=1e4+10,M=550,B=9,U=(1<<B)-1;
int f[N];
int nxt[N][M],cost[N][M],nxt2[N][2],nxt3[N][M];
int stt[M][M];
int n,m;string s;
string t[M];int val[M],len[M];
void slv(){
    cin>>n>>s;
    for(int i=1;i<=n;i++) cin>>t[i]>>val[i];
    memset(f,0xc0,sizeof(f));m=s.length();s=' '+s+' ';
    for(int i=1;i<=n;i++) len[i]=t[i].length(),t[i]=' '+t[i]+' ';
    nxt2[m+1][0]=m+1;nxt2[m+1][1]=m+1;
    for(int i=m;i>=1;i--){
        nxt2[i][0]=nxt2[i+1][0];
        nxt2[i][1]=nxt2[i+1][1];
        if(s[i]=='(') nxt2[i][0]=i;
        else nxt2[i][1]=i;
        for(int j=0;j<=U;j++){
            int pos=i;
            for(int k=0;k<B;k++){
                int op=(j>>k)&1;pos=nxt2[pos][op];
                if(pos>m) break;pos++;
            }nxt3[i][j]=pos;
        }
    }f[0]=0;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=min(B,len[i]);j++) stt[i][1]|=(t[i][j]==')')<<(j-1);
        for(int j=2;j<=len[i];j++){
            stt[i][j]=stt[i][j-1]>>1;
            if(j+B-1<=len[i]) stt[i][j]|=(t[i][j+B-1]==')')<<(B-1);
        }
    }
    for(int i=1;i<=m;i++){
        for(int j=1;j<=n;j++){
            int k=1,pos=i;
            while(k+B<=len[j]){
                int nps=nxt3[pos][stt[j][k]];
                if(nps<=m){
                    k+=B;cost[i][j]+=B*val[j];
                    pos=nps;
                }else{
                    break;
                }
            }
            for(;k<=len[j];k++){
                pos=nxt2[pos][t[j][k]-'('];
                if(pos>m) break;
                cost[i][j]+=val[j];pos++;
            }nxt[i][j]=pos;
            f[nxt[i][j]-1]=max(f[nxt[i][j]-1],f[i-1]+cost[i][j]);
        }f[i]=max(f[i],f[i-1]);
    }cout<<f[m]<<endl;
}
int main(){
    //freopen("1.in","r",stdin);
    //freopen("1.out","w",stdout);
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int t=1;//cin>>t;
    while(t--) slv();
    return 0;
}
```
