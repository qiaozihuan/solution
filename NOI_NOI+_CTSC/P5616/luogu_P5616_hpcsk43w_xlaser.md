根号分治？

在 $\sqrt{300}$ 以下的质数只有 $2,3,5,7,11,13,17$ 这 $7$ 个，他们的最多次数分别为 $8,5,3,2,2,2,2$。总共只有 $9\times 6\times 4\times 3\times 3\times 3\times 3=17496$ 种情况，可以直接暴力 dp。

在 $\sqrt{300}$ 以上的质数虽然比较多，但是一个数最多只会含有一个 $\sqrt{300}$ 以上的质数，所以在 dp 时不用记录之前大质数的状态。

所以定义 $f_{i,a,b,c,d,e,ff,g}$ 表示当前状态（包括之前的大质数）的 $\operatorname{lcm}$ 的和，$i$ 代表当前的质数有没有选，$a,b,c,d,e,ff,g$ 代表小质数的状态，也是直接暴力转移。

注意，这里不管是小质数还是大质数都是枚举的数字。设这种数字有 $n$ 个，转移就会有 $2^n - 1$ 种选这种数字的方法，要记得乘上。

讲的还是有些粗略了，具体的看代码吧。

:::success[代码]
实现的比较抽象，将就着看吧。

```cpp
#include <iostream>
#include <cstring>
#include <vector>
using namespace std;

typedef long long LL;

struct node{
    LL n2,n3,n5,n7,n11,n13,n17,dyy;
    node(){
        n2=n3=n5=n7=n11=n13=n17=dyy=0;
    }
}bb[310];

LL n,p;
LL cnt[310];
LL dp[9][6][4][3][3][3][3];
LL nxt[9][6][4][3][3][3][3];
LL f[2][9][6][4][3][3][3][3];
LL f2[2][9][6][4][3][3][3][3];
LL pow2[300010];
LL ccb[100][100];
vector<LL> bh[310];
LL ans=0;

LL pow(LL a,LL b){
    if(ccb[a][b]){
        return ccb[a][b];
    }
    LL ans=1;
    for(LL i=1;i<=b;i++){
        ans=ans*a%p;
    }
    return ccb[a][b]=ans;
}

int main(){
    cin>>n>>p;
    for(LL i=1;i<=300;i++){
        LL tmp=i;
        while(tmp%2==0){
            bb[i].n2++;
            tmp/=2;
        }
        while(tmp%3==0){
            bb[i].n3++;
            tmp/=3;
        }
        while(tmp%5==0){
            bb[i].n5++;
            tmp/=5;
        }
        while(tmp%7==0){
            bb[i].n7++;
            tmp/=7;
        }
        while(tmp%11==0){
            bb[i].n11++;
            tmp/=11;
        }
        while(tmp%13==0){
            bb[i].n13++;
            tmp/=13;
        }
        while(tmp%17==0){
            bb[i].n17++;
            tmp/=17;
        }
        bb[i].dyy=tmp;
        if(bb[i].dyy>1){
            bh[bb[i].dyy].push_back(i);
        }
    }
    for(LL i=1;i<=n;i++){
        LL x;
        cin>>x;
        cnt[x]++;
    }
    pow2[0]=1;
    for(LL i=1;i<=n;i++){
        pow2[i]=pow2[i-1]*2%p;
    }
    dp[0][0][0][0][0][0][0]=1;
    for(LL i=1;i<=300;i++){
        if(cnt[i]==0){
            continue;
        }
        if(bb[i].dyy>1){
            continue;
        }
        //[9][6][4][3][3][3][3]
        for(LL a=0;a<9;a++){
            for(LL b=0;b<6;b++){
                for(LL c=0;c<4;c++){
                    for(LL d=0;d<3;d++){
                        for(LL e=0;e<3;e++){
                            for(LL f=0;f<3;f++){
                                for(LL g=0;g<3;g++){
                                    nxt[a][b][c][d][e][f][g]=dp[a][b][c][d][e][f][g];
                                }
                            }
                        }
                    }
                }
            }
        }
        for(LL a=0;a<9;a++){
            for(LL b=0;b<6;b++){
                for(LL c=0;c<4;c++){
                    for(LL d=0;d<3;d++){
                        for(LL e=0;e<3;e++){
                            for(LL f=0;f<3;f++){
                                for(LL g=0;g<3;g++){
                                    (nxt[max(a,bb[i].n2)]
                                    [max(b,bb[i].n3)]
                                    [max(c,bb[i].n5)]
                                    [max(d,bb[i].n7)]
                                    [max(e,bb[i].n11)]
                                    [max(f,bb[i].n13)]
                                    [max(g,bb[i].n17)]
                                    +=dp[a][b][c][d][e][f][g]*(pow2[cnt[i]]-1+p)%p)%=p;
                                }
                            }
                        }
                    }
                }
            }
        }
        for(LL a=0;a<9;a++){
            for(LL b=0;b<6;b++){
                for(LL c=0;c<4;c++){
                    for(LL d=0;d<3;d++){
                        for(LL e=0;e<3;e++){
                            for(LL f=0;f<3;f++){
                                for(LL g=0;g<3;g++){
                                    dp[a][b][c][d][e][f][g]=nxt[a][b][c][d][e][f][g];
                                }
                            }
                        }
                    }
                }
            }
        }
    }
    for(LL a=0;a<9;a++){
        for(LL b=0;b<6;b++){
            for(LL c=0;c<4;c++){
                for(LL d=0;d<3;d++){
                    for(LL e=0;e<3;e++){
                        for(LL ff=0;ff<3;ff++){
                            for(LL g=0;g<3;g++){
                                f[0][a][b][c][d][e][ff][g]=dp[a][b][c][d][e][ff][g]
                                *pow(2,a)%p
                                *pow(3,b)%p
                                *pow(5,c)%p
                                *pow(7,d)%p
                                *pow(11,e)%p
                                *pow(13,ff)%p
                                *pow(17,g)%p;
                            }
                        }
                    }
                }
            }
        }
    }
    for(LL dyy=2;dyy<=300;dyy++){
        for(LL i:bh[dyy]){
            if(cnt[i]==0){
                continue;
            }
            for(int j=0;j<=1;j++){
                for(LL a=0;a<9;a++){
                    for(LL b=0;b<6;b++){
                        for(LL c=0;c<4;c++){
                            for(LL d=0;d<3;d++){
                                for(LL e=0;e<3;e++){
                                    for(LL ff=0;ff<3;ff++){
                                        for(LL g=0;g<3;g++){
                                            f2[j][a][b][c][d][e][ff][g]=f[j][a][b][c][d][e][ff][g];
                                        }
                                    }
                                }
                            }
                        }
                    }
                }
            }
            for(LL j=0;j<=1;j++){
                LL sum=(pow2[cnt[i]]-1+p)%p;
                if(j==0){
                    sum=sum*dyy%p;
                }
                for(LL a=0;a<9;a++){
                    for(LL b=0;b<6;b++){
                        for(LL c=0;c<4;c++){
                            for(LL d=0;d<3;d++){
                                for(LL e=0;e<3;e++){
                                    for(LL ff=0;ff<3;ff++){
                                        for(LL g=0;g<3;g++){
                                            LL sum2=sum;
                                            sum2=sum2
                                            *pow(2,max(a,bb[i].n2)-a)%p
                                            *pow(3,max(b,bb[i].n3)-b)%p
                                            *pow(5,max(c,bb[i].n5)-c)%p
                                            *pow(7,max(d,bb[i].n7)-d)%p
                                            *pow(11,max(e,bb[i].n11)-e)%p
                                            *pow(13,max(ff,bb[i].n13)-ff)%p
                                            *pow(17,max(g,bb[i].n17)-g)%p;
                                            (f[1]
                                            [max(a,bb[i].n2)]
                                            [max(b,bb[i].n3)]
                                            [max(c,bb[i].n5)]
                                            [max(d,bb[i].n7)]
                                            [max(e,bb[i].n11)]
                                            [max(ff,bb[i].n13)]
                                            [max(g,bb[i].n17)]
                                            +=f2[j][a][b][c][d][e][ff][g]*sum2%p)%=p;
                                        }
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
        for(LL a=0;a<9;a++){
            for(LL b=0;b<6;b++){
                for(LL c=0;c<4;c++){
                    for(LL d=0;d<3;d++){
                        for(LL e=0;e<3;e++){
                            for(LL ff=0;ff<3;ff++){
                                for(LL g=0;g<3;g++){
                                    f[0][a][b][c][d][e][ff][g]=(f[0][a][b][c][d][e][ff][g]+f[1][a][b][c][d][e][ff][g])%p;
                                    f[1][a][b][c][d][e][ff][g]=0;
                                }
                            }
                        }
                    }
                }
            }
        }
    }
    for(LL a=0;a<9;a++){
        for(LL b=0;b<6;b++){
            for(LL c=0;c<4;c++){
                for(LL d=0;d<3;d++){
                    for(LL e=0;e<3;e++){
                        for(LL ff=0;ff<3;ff++){
                            for(LL g=0;g<3;g++){
                                ans=(ans+f[0][a][b][c][d][e][ff][g])%p;
                            }
                        }
                    }
                }
            }
        }
    }
    cout<<ans;
    return 0;
}
```
:::
