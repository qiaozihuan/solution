哦耶，我爱吃屎。

首先得先解决这个胡牌距离怎么算的问题，很明显是个 dp，不过这里数据范围足够小，写得漂亮还是丑就都无所谓了，正确就行。我的做法是 $dp_{i,j,k,l,r}$ 表示考虑了前 $i$ 种牌，组了 $j$ 个刻子或顺子，组了 $k$ 个雀头，$l$ 个将要组成顺子的 $(i-1,i)$ 牌对，$r$ 个将要组成顺子的单张 $i$，这种情况下最小的胡牌距离是多少。转移只需要枚举多少个顺子从 $i$ 这里起头，再在这个基础上再决定 $i$ 要不要组一个刻子或者一个雀头。最后答案是 $dp_{34,4-d,1,0,0}$，其中 $d$ 是附露数。

解决了胡牌距离之后就直接模拟打麻将的过程，维护每个人的附露数，当前玩家和出牌方向，牌山直接读进来转成数字编号。然后每回合流程如下：

1. 先判定是否需要摸牌（因为可能这个回合是上回合吃/碰后的回合，这时不应摸牌），如果需要就摸一张牌；
2. 判断这个玩家是否自摸了，具体来说就是跑一遍 dp 看胡牌距离是不是 $0$；
3. 没有自摸，处理三种特殊牌，```PASS``` 只需要把当前玩家往后调一个位置，```REVERSE``` 把出牌方向标记翻转，```DOUBLE``` 把当前玩家往前调一个位置；（这样做的原因是每回合结束之后会固定按照出牌方向的标记把当前玩家向后移一个位置，因此 ```PASS``` 只需要额外向后调一个位置，```DOUBLE``` 向前调一个位置来抵消这个固定的后移操作）
4. 没有特殊牌，那么玩家将会打出一张普通牌，按照题意选择打牌后胡牌距离最小的，如果有多张可选选牌编号最大的，这里只需要依次枚举每一张牌，删掉他跑一次 dp 比较胡牌距离；
5. 打出这张牌，接下来依次判定这张牌可能带来的影响；
6. 首先判定有没有荣胡，带上这张牌跑一次 dp 就能判断，注意按照出牌顺序来判定；
7. 没有荣胡，判定有没有玩家碰，首先自己要有两张一样的这种牌，然后碰了之后胡牌距离要严格减少，判定的时候删掉这两张牌，附露数量加一，跑一遍 dp 判定。如果最终决定吃，那么标记一下下回合不摸牌，并且把当前玩家设置成碰的人的上家；
8. 没有碰，判定下家是否吃，要求吃了之后胡牌距离严格减小，如果有多种吃的方法选牌较大的。因此我们直接从大到小判定，遇到第一个合法的直接吃就可以，判定方法也是删掉自己的两张牌，加一个附露数，跑 dp。如果吃了标记下回合不摸牌；
9. 所有打出牌造成的影响结算完毕，当前玩家标记按照出牌方向来到下一家，本回合结束。

不断重复这个过程，如果有自摸或者荣胡直接输出谁赢了退出程序就行，如果打完了整个牌堆就是流局。

```
#include<iostream>
#include<cstdio>
#include<string>
#include<map>
#include<vector>
#include<algorithm>
#include<cstring>
using namespace std;
const int N=148,M=37;
int dp[41][5][2][5][5];//考虑了前几张牌 凑了几个刻子和顺子 有没有雀头 有几个要作为顺子的 (i-1,i) 有几个要作为顺子的 i 这时的胡牌距离
//1m~9m 1~9 1p~9p 10~18 1s~9s 19~27 东南西北白发中 28~34 PASS 35 REVERSE 36 DOUBLE 37
map<string,int> mp;
vector<int> v[4],P;
string s1[11],s2[11],s[M+1];
int cnt[4],now,tag,tot;
bool flag;
inline bool check(int id)
{
    return (id>=3&&id<=9)||(id>=12&&id<=18)||(id>=21&&id<=27);
}
inline int calc(vector<int> &v,int d)
{
    for(int i=0;i<=M;++i)
        for(int j=0;j<=4;++j)
            for(int k=0;k<2;++k)
                for(int l=0;l<=4;++l)
                    for(int r=0;r<=4;++r)
                        dp[i][j][k][l][r]=1e9;
    dp[0][0][0][0][0]=0;
    for(int i=0;i<M-3;++i)
        for(int j=0;j<=4-d;++j)
            for(int k=0;k<2;++k)
                for(int l=0;l<=(check(i+1)? 4:0)&&j+l<=4-d;++l)
                    for(int r=0;r<=(check(i+2)? 4:0)&&j+l+r<=4-d;++r)
                        if(dp[i][j][k][l][r]<1e9)
                            for(int p=0;p<=(check(i+3)? 4:0)&&j+l+r+p<=4-d;++p)
                            {
                                dp[i+1][j+l][k][r][p]=min(dp[i+1][j+l][k][r][p],dp[i][j][k][l][r]+max(l+r+p-v[i+1],0));
                                if(!k&&l+r+p<=2)
                                    dp[i+1][j+l][1][r][p]=min(dp[i+1][j+l][1][r][p],dp[i][j][k][l][r]+max(l+r+p+2-v[i+1],0));
                                if(j+l<4-d&&l+r+p<=1)
                                    dp[i+1][j+l+1][k][r][p]=min(dp[i+1][j+l+1][k][r][p],dp[i][j][k][l][r]+max(l+r+p+3-v[i+1],0));
                            }
    return dp[M-3][4-d][1][0][0];
}
inline void mopai(int id)
{
    ++v[id][P[++tot]];
    cout<<(char)(id+'A')<<" IN "<<s[P[tot]]<<'\n';
}
inline void chupai(int id,int num)
{
    --v[id][num];
    cout<<(char)(id+'A')<<" OUT "<<s[num];
    if(num!=35)
        cout<<'\n';
    else
        cout<<" "<<(char)((id+tag)%4+'A')<<'\n';
}
inline void zimo(int id)
{
    cout<<(char)(id+'A')<<" SELFDRAWN\n";
    cout<<(char)(id+'A')<<" WIN\n";
    exit(0);
}
inline void rong(int id)
{
    cout<<(char)(id+'A')<<" RON\n";
    cout<<(char)(id+'A')<<" WIN\n";
    exit(0);
}
inline void checkrong(int id,int pos)
{
    for(int i=1;i<=3;++i)
    {
        int x=(id+i*tag)%4;
        ++v[x][pos];
        if(!calc(v[x],cnt[x]))
            rong(x);
        --v[x][pos];
    }
}
inline void peng(int id,int pos)
{
    cout<<(char)(id+'A')<<" PONG "<<s[pos]<<" "<<s[pos]<<" "<<s[pos]<<'\n';
}
inline void checkpeng(int id,int pos)
{
    for(int i=0;i<4;++i)
        if(i!=id&&v[i][pos]>=2&&cnt[i]<4)
        {
            int tmp=calc(v[i],cnt[i]);
            v[i][pos]-=2;
            ++cnt[i];
            if(calc(v[i],cnt[i])<tmp)
            {
                peng(i,pos);
                now=(i+3*tag)%4;
                flag=1;
            }
            else
            {
                v[i][pos]+=2;
                --cnt[i];
            }
        }
}
inline void chi(int id,int pos)
{
    cout<<(char)(id+'A')<<" CHOW "<<s[pos]<<" "<<s[pos+1]<<" "<<s[pos+2]<<'\n';
}
inline void checkchi(int id,int pos)
{
    int x=(id+tag)%4,tmp=calc(v[x],cnt[x]);
    if(cnt[x]==4)
        return;
    for(int i=0;i<=2;++i)
        if(check(pos-i+2))
        {
            ++v[x][pos];
            if(v[x][pos-i]&&v[x][pos-i+1]&&v[x][pos-i+2])
            {
                --v[x][pos-i];
                --v[x][pos-i+1];
                --v[x][pos-i+2];
                ++cnt[x];
                if(calc(v[x],cnt[x])<tmp)
                {
                    chi(x,pos-i);
                    flag=1;
                    break;
                }
                ++v[x][pos-i];
                ++v[x][pos-i+1];
                ++v[x][pos-i+2];
                --cnt[x];
            }
            --v[x][pos];
        }
}
int main()
{
    for(int i=1;i<=9;++i)
        s1[i]=(char)(i+'0');
    s2[1]='M';
    s2[2]='P';
    s2[3]='S';
    for(int j=1;j<=3;++j)
        for(int i=1;i<=9;++i)
        {
            mp[s1[i]+s2[j]]=++tot;
            s[tot]=s1[i]+s2[j];
        }
    mp["E"]=++tot;
    s[tot]="E";
    mp["S"]=++tot;
    s[tot]="S";
    mp["W"]=++tot;
    s[tot]="W";
    mp["N"]=++tot;
    s[tot]="N";
    mp["B"]=++tot;
    s[tot]="B";
    mp["F"]=++tot;
    s[tot]="F";
    mp["Z"]=++tot;
    s[tot]="Z";
    mp["PASS"]=++tot;
    s[tot]="PASS";
    mp["REVERSE"]=++tot;
    s[tot]="REVERSE";
    mp["DOUBLE"]=++tot;
    s[tot]="DOUBLE";
    for(int i=0;i<4;++i)
        v[i].resize(M+1);
    P.resize(N+1);
    tot=0;
    for(int i=1;i<=N;++i)
    {
        string tmp;
        cin>>tmp;
        P[i]=mp[tmp];
    }
    tag=1;
    for(int i=1;i<=13;++i)
        for(int j=0;j<4;++j)
            mopai(j);
    while(tot<N)
    {
        if(!flag)
            mopai(now);
        flag=0;
        if(!calc(v[now],cnt[now]))
            zimo(now);
        if(v[now][35])
        {
            chupai(now,35);
            now=(now+tag)%4;
        }
        else if(v[now][36])
        {
            chupai(now,36);
            tag=4-tag;
        }
        else if(v[now][37])
        {
            chupai(now,37);
            now=(now+3*tag)%4;
        }
        else
        {
            int res=1e9,pos=0;
            for(int j=1;j<=34;++j)
                if(v[now][j])
                {
                    --v[now][j];
                    int val=calc(v[now],cnt[now]);
                    if(val<=res)
                    {
                        res=val;
                        pos=j;
                    }
                    ++v[now][j];
                }
            chupai(now,pos);
            checkrong(now,pos);
            checkpeng(now,pos);
            if(!flag)
                checkchi(now,pos);
        }
        now=(now+tag)%4;
    }
    cout<<"DRAW\n";
    return 0;
}
```
