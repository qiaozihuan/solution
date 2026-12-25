场切了，但是做法复杂度 $\Theta(2^{n+m}m)$。如果需要看 $\Theta(2^{n+m})$ 做法请忽略这篇题解。

有一个结论：选中的行、列全部涂白色，是最优的。

假设选的行数集合为 $S$，列数集合为 $T$。考虑证明这个结论，不妨对有效数对 $(a,b,c,d)$ 分类讨论：

- 对于 $a,b\notin S,c,d\notin T$，则无论修改操作怎么修改，$(a,b,c,d)$ 对答案的贡献都没有影响。
- 反之，画图即可得到，这样做修改操作会让 $(a,b,c,d)$ 对答案的贡献清零。

也就是说，这样操作达到了答案下界。

显然有 $\Theta(2^{n+m}n^2m^2)$ 做法，即枚举 $S,T$，对不包含于 $S,T$ 的部分暴力做。但这个做法烂完了。

考虑先枚举 $S$，那么就可以确定 $a,b$ 的范围了。记 $cnt_{c,d}$ 表示对于固定的 $c,d$，满足 $a,b\notin S$ 的合法 $(a,b,c,d)$ 数对个数。

记录 $f_{T'}$ 表示 $T=S-T'$ 时的答案。显然有：

- $f_0=0$。
- 当 $T'>0$，有 $f_{T'}=f_{T'-\operatorname{lowbit}(T')}+\sum\limits_{i\in T'-\operatorname{lowbit}(T')}cnt_{\log_2T'-\operatorname{lowbit}(T'),i}$。

到这里，算法设计部分就结束了。$\log_2$ 的值一定要预处理。

卡常技巧：可以这样枚举 $i\in T'-\operatorname{lowbit}(T')$：

```cpp
for (int TT=T-(T&-T);TT;TT-=(TT&-TT))
    f[T]+=c[lg[T&-T]][lg[TT&-TT]];
```

反正对我自己的代码是有用的，可以 $70\to 100$。

完整代码（实现与上述文字略有差异）：

```cpp
#include <iostream>
using namespace std;
#define int long long//我也不知道为什么 long long 比 int 快
#define uint unsigned long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=13;
int Tcase,n,m,k,lg[1ll<<N],a[N][N],c[N][N],f[1ll<<N],cnt[N*N*N*N],cc;
pair<pii,pii>e[N*N*N*N];
uint rs;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>Tcase;
    lg[0]=-1;
    fo(i,1,(1ll<<12)+5)
        lg[i]=lg[i>>1]+1;
    while (Tcase--){
        cin>>n>>m>>k;
        fo(i,0,n-1)
            fo(j,0,m-1)
                cin>>a[i][j];
        cc=0,rs=0;
        fo(A,0,n-1)
            fo(B,0,m-1)
                fo(C,A+1,n-1)
                    fo(D,B+1,m-1)
                        if (a[A][B]==a[C][D]&&a[C][B]==a[A][D]&&a[A][B]!=a[C][B])
                            e[++cc]={{A,B},{C,D}};
        fo(S,0,(1ll<<n)-1){
            fo(i,0,m-1)
                fo(j,0,m-1)
                    c[i][j]=0;
            fo(i,1,cc)
                if (((S>>e[i].fr.fr)&1)&&((S>>e[i].sc.fr)&1))
                    c[e[i].fr.sc][e[i].sc.sc]++;
            f[0]=0,cnt[0]++;
            fo(T,1,(1ll<<m)-1){
                f[T]=f[T-(T&-T)];
                for (int TT=T-(T&-T);TT;TT-=(TT&-TT))
                    f[T]+=c[lg[T&-T]][lg[TT&-TT]];
                cnt[f[T]]++;
            }
        }
        fo(i,0,n*n*m*m){
            uint s=1;
            fo(j,1,k)
                s*=cnt[i];
            rs+=s,cnt[i]=0;
        }
        cout<<rs<<'\n';
    }
    return 0;
}
```
