模拟赛出了 $s\le 256,n\le 10^5$ 的加强版，这根本就不真实。

考虑本题数据怎么做。下面令 $s=8$。发现每个人初始 $s$ 张牌比较难以处理，所以先不考虑。此时关于每个颜色的操作可以提取出来单独做，然后总答案就是所有颜色答案的最小值。枚举 $4^4$ 种初始情况模拟出每种情况最大能到那个操作，这部分是 $O(4^4n)$ 的。

然后背包算出所有人每种牌数情况最大能到哪，口算出每次转移的情况数是 $C_7^3=35$ 个，直接做 $O(35s^5)$ 足以通过本题。注意到在进行第 $i$ 轮转移时总牌数为 $4i$，所以可以直接不计最后一个人的状态即可简单优化到 $O(35s^4)$。具体来说就是记录 $f_{s,i,j,k}$ 表示处理了前 $s$ 个颜色，前三个人的卡牌数分别是 $i,j,k$ 时的最优解，每次转移到每个人牌数分别多 $(a,b,c)$ 的情况，其中 $a+b+c\le 4$。

更大数据范围的做法有空补。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ull=unsigned long long;
#define pii pair<int,int>
#define fi first
#define se second

int read(){
    int s=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
    while(c>='0'&&c<='9'){s=s*10+c-'0';c=getchar();}
    return s*f;
}
const int Q=2e5+5;
const int V=(1<<8);
const int N=270;

int n,q;
struct node{
    int op,x,y,k,ty;
}a[Q];
vector<int> p[N];
int f[N][N][N][2];
int fr[5],cnt[5];
struct n2{
    int x1,x2,x3;
}b[40];
int tot,mp[5][5][5];
int g[N][40];

void getans(int s){
    int m=p[s].size();
    for(int i=1;i<=35;i++)g[s][i]=1;
    for(int st=0;st<V;st++){
        for(int i=1;i<=4;i++)cnt[i]=0;
        for(int i=1;i<=4;i++){
            int x=((st>>((i-1)<<1))&3);
            fr[i]=x+1;cnt[x+1]++;
        }
        int pos=mp[cnt[1]][cnt[2]][cnt[3]];
        int flag=0,res=1;
        for(int i=0;i<m;i++){
            int t=p[s][i],op=a[t].op;
            if(op==1){
                int x=a[t].x,y=a[t].y,k=a[t].k,ty=a[t].ty;
                if(ty==1){
                    if(cnt[x]>0&&fr[k]==y){
                        fr[k]=x;cnt[x]++;cnt[y]--;
                    }else{flag=1,res=t;break;}
                }else if(cnt[x]<=0||fr[k]==y){flag=1,res=t;break;}
            }else{
                if(cnt[a[t].x]==4)
                    cnt[a[t].x]=fr[1]=fr[2]=fr[3]=fr[4]=0;
                else{flag=1,res=t;break;}
            }
        }
        if(!flag)res=q+1;
        g[s][pos]=max(g[s][pos],res);
    }
}

int solve(){
    q=read();n=8;
    for(int i=1;i<=n;i++)p[i].clear();
    for(int i=1;i<=q;i++){
        int x;char c;
        scanf("%d %c",&x,&c);
        if(c=='A'){
            int y=read();char sk[3],ans[4];
            scanf("%2s %3s",sk,ans);
            int s=sk[0]-'0',k=sk[1]-'A'+1,ty=(ans[0]=='y')?1:0;
            a[i]={1,x,y,k,ty};p[s].push_back(i);
        }else{
            int s=read();
            a[i]={2,x,0,0,0};
            p[s].push_back(i);
        }
    }
    for(int i=1;i<=n;i++)getans(i);
    for(int i=0;i<=n;i++)
        for(int j=0;j<=n;j++)
            for(int k=0;k<=n;k++)
                f[i][j][k][1]=f[i][j][k][0]=0;
    int now=1,old=0;
    f[0][0][0][old]=q+1;
    for(int s=1;s<=n;s++){
        for(int i=0;i<=n;i++)
            for(int j=0;j<=n;j++)
                for(int k=0;k<=n;k++)
                    f[i][j][k][now]=0;
        for(int t=1;t<=35;t++){
            int x1=b[t].x1,x2=b[t].x2,x3=b[t].x3,v=g[s][t];
            for(int i=0;i<=n;i++)
                for(int j=0;j<=n;j++)
                    for(int k=0;k<=n;k++)
                        f[i+x1][j+x2][k+x3][now]=max(
                            f[i+x1][j+x2][k+x3][now],
                            min(v,f[i][j][k][old])
                        );
        }
        swap(old,now);
    }
    int v=f[n][n][n][old];
    return v==q+1?0:v;
}

signed main(){
    for(int st=0;st<V;st++){
        for(int i=1;i<=4;i++)cnt[i]=0;
        for(int i=1;i<=4;i++){
            int x=((st>>((i-1)<<1))&3);
            fr[i]=x+1;cnt[x+1]++;
        }
        if(!mp[cnt[1]][cnt[2]][cnt[3]]){
            mp[cnt[1]][cnt[2]][cnt[3]]=++tot;
            b[tot].x1=cnt[1],b[tot].x2=cnt[2],b[tot].x3=cnt[3];
        }
    }
    int ans=solve();
    if(ans==0)puts("yes");
    else printf("no\n%d\n",ans);

    return 0;
}
```
