感觉这道题的难点在于计算和牌距离。

----

接下来以作者写代码的顺序将这道题的代码过程剖析一下。

(四个人在代码中分别编号 $0\sim 3$。）

### 第一部分：基础操作

大概就是输出、输入什么的封装一下。

```cpp
string cd[39]={"","1M","2M","3M","4M","5M","6M","7M","8M","9M","1P","2P","3P","4P","5P","6P","7P","8P","9P","1S","2S","3S","4S","5S","6S","7S","8S","9S","E","S","W","N","B","F","Z","PASS","REVERSE","DOUBLE"};
// cd 牌类型
int cnt[4][39],cur,rev,mc[4],dis[4];
// cnt 记录每个人某种牌有多少
// cur 当前操作人编号
// rev 是否反向
// mc 每个人的鸣牌数
// dis 每个人当前手牌的和牌距离
int cardset[155],cp;
// cardset 牌堆
// cp 牌堆顶编号
inline int getcd(string s){for(int i=1;i<=37;i++)if(s==cd[i])return i;return 114514;}
// getcd 摸牌
inline void mov(int &cur){cur=(cur+1+(rev<<1))&3;}
// mov 向 rev 的方向将 cur 移动一个人
inline void remov(){cur=(cur+1+(!rev<<1))&3;}
// remov 向 rev 的反向将 cur 移动一个人
inline void in(){cout<<(char)('A'+cur)<<" IN "<<cd[cardset[++cp]]<<'\n';cnt[cur][cardset[cp]]++;}
// in 摸牌输出
inline void out(int p){cout<<(char)('A'+cur)<<" OUT "<<cd[p]<<'\n';cnt[cur][p]--;}
// out 切牌输出
inline void pong(int x,int p){cout<<(char)('A'+x)<<" PONG "<<cd[p]<<' '<<cd[p]<<' '<<cd[p]<<'\n';}
// pong 碰牌输出
inline void chow(int x,int p){cout<<(char)('A'+x)<<" CHOW "<<cd[p]<<' '<<cd[p+1]<<' '<<cd[p+2]<<'\n';}
// chow 吃牌输出
inline void pass(){cnt[cur][35]--;cout<<(char)('A'+cur)<<" OUT PASS ";mov(cur);cout<<(char)('A'+cur)<<'\n';}
// pass PASS 的特殊输出
inline void win(int p){cout<<(char)('A'+p)<<" WIN\n";exit(0);}
// win 编号 p 的人 win 的输出及结束
inline void chkwin(int p,bool op){if(!calc(p))cout<<(char)('A'+p)<<' '<<(op?"SELFDRAWN":"RON")<<'\n',win(p);}
// chkwin 用 calc 函数计算和牌距离，如果为 0 则和牌
```

`calc` 的实现在第四部分。

还有主函数的框架：

```cpp
int main(){
    std::ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    string s;
    for(int i=1;i<=148;i++) cin>>s,cardset[i]=getcd(s);
    for(int i=1;i<=52;i++) in(),mov(cur);
    for(int i=0;i<=3;i++) dis[i]=calc(i);
    for(int i=53;i<=148;i++) in(),chk(),mov(cur);
    cout<<"DRAW\n";
    return 0;
}
// chk 是计算该切什么牌的部分
``` 

实际上这么写完之后，框架有了，接下来整个问题就分成了若干个小问题了。

### 第二部分：计算切牌

按题意来即可。先判特殊牌，再判最小和牌距离。切牌切出去的响应留给下部分。

```cpp
inline void chk(){
    if(cnt[cur][35]) return pass();         // PASS
    if(cnt[cur][36]) return rev^=1,out(36); // REVERSE
    if(cnt[cur][37]) return out(37),remov();// DOUBLE
    chkwin(cur,1);// 特判是否自摸
    int q=114514,mx=0;
    // q 表示最小和牌距离
    // mx 表示为了 q 要切什么牌
    for(int i=34;i>=1;i--){//有相同距离的取编号最大
        if(cnt[cur][i]){
            cnt[cur][i]--;
            int k=calc(cur);
            cnt[cur][i]++;
            if(k<q) q=k,mx=i;
        }
    }
    dis[cur]=q;
    out(mx);call(mx);
    // call 就是切牌响应
}
```

### 第三部分 切牌响应

这部分也是按题意来。注意响应有优先级次序：

1. 先判和牌。有头跳（即需按顺序），我们之前写的 `mov` 函数就有用了。
2. 再判碰牌。由于最多只有一家响应所以实现随意。
3. 最后判吃牌，只有下家能吃。注意字牌不能被吃，`89M1P` 不能吃等等。

注意此时算距离的时候要将鸣的牌删去，副露数加一。

```cpp
inline void call(int op){
    // 和牌
    int q=cur;mov(q);
    while(q!=cur){
        cnt[q][op]++;
        chkwin(q,0);
        cnt[q][op]--;
        mov(q);
    }
    // 碰牌
    q=cur;mov(q);
    while(q!=cur){
        if(cnt[q][op]>=2){
            cnt[q][op]-=2;
            mc[q]++;
            int x=calc(q);
            if(x<dis[q]){
                dis[q]=x;
                pong(q,op);
                cur=q;
                return chk();
            }
            else cnt[q][op]+=2,mc[q]--;
            break;
        }
        mov(q);
    }
    // 吃牌
    q=cur;mov(q);
    if(op<=27){
        cnt[q][op]++;
        for(int i=1;i>=-1;i--){
            if((op+i)%9>1){
                if(cnt[q][op+i]&&cnt[q][op+i-1]&&cnt[q][op+i+1]){
                    cnt[q][op+i-1]--,cnt[q][op+i]--,cnt[q][op+i+1]--;mc[q]++;
                    int x=calc(q);
                    if(x<dis[q]){
                        dis[q]=x;
                        chow(q,op+i-1);
                        cur=q;return chk();
                    }
                    cnt[q][op+i-1]++,cnt[q][op+i]++,cnt[q][op+i+1]++;mc[q]--;
                }
            }
        }
        cnt[q][op]--;
    }
}
```

### 第四部分 和牌距离

注意到我们的 `calc` 函数会调用上百次，所以简单的搜索剪枝优化可能无法通过。（~~我不知道我没写过~~）

考虑使用 dp 解决。按照牌的种类从前往后 dp。我们将和牌距离视作向虚空借牌并扔掉无用牌。

发现对于某一种牌，只有它前面两种牌的已用的数量可能会影响决策，所以可以将状态进行压缩。且由于和牌肯定需要 $14$ 张所以不用管扔掉的牌。

那么我们记 $f_{i,a,b,c,d=0/1}$ 表示当前计算到第 $i$ 种牌，$i-1$ 用了 $a$ 张，$i-2$ 用了 $b$ 张，为了达到 $c$ 个面子 $d$ 个雀头所需要借几张牌。

可以考虑使用刷表法，也就是目前我们有 $f_{i-1,a,b,c,d}$，要往后转移。

借东西这个概念把它具象一下，设 $g(k,d)$ 表示为了总共有 $d$ 张编号为 $k$ 的牌，要借几张 $k$。显然 $g(k,d)=\max(0,d-cnt_{k,d})$，其中 `cnt` 是已有的牌。

再设 $w=f_{i-1,a,b,c,d}-g(i-1,b)-g(i-2,a)$。准备工作做完了，开始转移。

- 什么都不干。$f_{i,b,0,c,d}=\min(f_{i,b,0,c,d},w+g(i-1,b)+g(i-2,a))$。
- 补一个雀头。$f_{i,b,2,c,1}=\min(f_{i,b,2,c,1},w+g(i,2)+g(i-1,b)+g(i-2,a))$。
- 补 $k\in\{1,2\}$ 个顺子。$f_{i,b+k,k,c+k,d}=\min(f_{i,b+k,k,c+k,d},w+g(i,k)+g(i-1,b+k)+g(i-2,a+k)$。
- 补一个雀头加 $k\in \{1,2\}$ 个顺子。$f_{i,b+k,k+2,c+k,1}=\min(f_{i,b+k,k+2,c+k,1},w+g(i,k+2)+g(i-1,b+k)+g(i-2,a+k)$。
- 补一个刻子。$f_{i,b,3,c+1,d}=\min(f_{i,b,3,c+1,d},w+g(i,3)+g(i-1,b)+g(i-2,a))$。
- 补一个刻子加一个顺子。$f_{i,b+1,4,c+2,d}=\min(f_{i,b+1,4,c+2,d},w+g(i,4)+g(i-1,b+1)+g(i-2,a+1))$。

注意由于三个相同顺子相当于三个刻子所以可以少分讨一点。

`1M2M1P2P1S2S` 和字牌这些种类的牌没法补一个顺子，所以只需要分前两种即可。具体实现看代码：

```cpp
int dp[35][5][5][5][2],op;
inline int getn(int op,int cd,int num){return max(0,num-cnt[op][cd]);}
inline void cmin(int &x,int y){if(x>y) x=y;}
inline void solve1(int l,int r,int op){
    for(int k=l;k<=r;k++)
    for(int a=0;a<=4;a++)
    for(int b=0;b<=4;b++)
    for(int c=0;c<=4;c++)
    for(int d=0;d<=1;d++){
        int res=dp[k-1][a][b][c][d];
        if(res>114514) continue;
        cmin(dp[k][b][0][c][d],res);
        // cout<<k<<' '<<a<<' '<<b<<' '<<c<<' '<<d<<' '<<res<<'\n';
        if(!d) cmin(dp[k][b][2][c][1],res+getn(op,k,2));
        if(c<4) cmin(dp[k][b][3][c+1][d],res+getn(op,k,3));
    }
}
inline void solve2(int l,int r,int op){
    for(int k=l;k<=r;k++)
    for(int a=0;a<=4;a++)
    for(int b=0;b<=4;b++)
    for(int c=0;c<=4;c++)
    for(int d=0;d<=1;d++){
        int res=dp[k-1][a][b][c][d]-getn(op,k-1,b)-getn(op,k-2,a);
        if(res>114514) continue;
        // cout<<k<<' '<<a<<' '<<b<<' '<<c<<' '<<d<<' '<<res<<'\n';
        cmin(dp[k][b][0][c][d],res+getn(op,k-1,b)+getn(op,k-2,a));
        if(!d) cmin(dp[k][b][2][c][1],res+getn(op,k,2)+getn(op,k-1,b)+getn(op,k-2,a));
        if(c<4) cmin(dp[k][b][3][c+1][d],res+getn(op,k,3)+getn(op,k-1,b)+getn(op,k-2,a));
        if(a<4&&b<4&&c<3) cmin(dp[k][b+1][4][c+2][d],res+getn(op,k,4)+getn(op,k-1,b+1)+getn(op,k-2,a+1));
        if(a<4&&b<4&&c<4&&!d) cmin(dp[k][b+1][3][c+1][1],res+getn(op,k,3)+getn(op,k-1,b+1)+getn(op,k-2,a+1));
        if(a<3&&b<3&&c<3&&!d) cmin(dp[k][b+2][4][c+2][1],res+getn(op,k,4)+getn(op,k-1,b+2)+getn(op,k-2,a+2));
        if(a<4&&b<4&&c<4) cmin(dp[k][b+1][1][c+1][d],res+getn(op,k,1)+getn(op,k-1,b+1)+getn(op,k-2,a+1));
        if(a<3&&b<3&&c<3) cmin(dp[k][b+2][2][c+2][d],res+getn(op,k,2)+getn(op,k-1,b+2)+getn(op,k-2,a+2));
    }
}
inline int calc(int op){
    memset(dp,0x3f,sizeof dp);
    dp[0][0][0][mc[op]][0]=0;
    solve1(1,2,op);
    solve2(3,9,op);
    solve1(10,11,op);
    solve2(12,18,op);
    solve1(19,20,op);
    solve2(21,27,op);
    solve1(28,34,op);
    int ans=dp[34][0][0][4][1];
    for(int i=0;i<=3;i++)
    for(int j=0;j<=3;j++)
        ans=min(ans,dp[34][i][j][4][1]);
    return ans;
}
```

整体代码拼一拼就有了。
