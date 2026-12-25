### 前言
为什么大家都这么强，人均代码长度1k，我却写了11k，还跑得很慢。
### 思路
学过初一数学的小朋友们都知道，有句口诀叫奇中偶范。也就是说，合并后的位置是以 $k$ 进制拆开后所有数的**带权中位数**的位置。

学过数位DP的小朋友们都知道，这种给一段区间，让你计数的题有很多都是**数位DP**。

因此，我们考虑数位DP。按照惯例，先想长度小于上限的答案怎么统计。

考虑先枚举长度、所有数的总和、最终会合并到的位置 $pos$、$1\sim pos$ 位置数的和、第 $pos$ 个位置是什么数以及第 $pos+1$ 个位置是什么数，接下来，我们发现问题转化为了求长度为 $i$，总和为 $j$ 的方案数（记录方案数的原因是要将两段区间的代价合并）以及代价和。考虑数位DP，设 $dp_{i,j}$ 为考虑到第 $i$ 个位置、且当前和为 $j$ 的代价和，$g_{i,j}$ 为方案数，有转移：

$$dp_{i,j}=\sum (dp_{i-1,j-k}+k(n+1-i)\times g_{i-1,j-k})$$

$$g_{i,j}=\sum g_{i-1,j-k}$$

这样你就做完了长度小于上限的情况。考虑长度等于上限怎么做。其实这就是把状态多加了“有无顶到上界”这一维，转移时特殊判断一下即可。注意合并区间时也要判断两边有无顶到上界。

细节还是很多的，代码也很丑。
### AC code:
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int wei[55],dp[55][55][230][2],g[55][230],ge1[55][55][230][2],ge2[55][230];
int ggg[55][55][230][2],ge3[55][55][230][2];//ge代表题解中的g
int get(int x,int k){
    memset(dp,0,sizeof(dp));
    memset(g,0,sizeof(g));
    memset(ge1,0,sizeof(ge1));
    memset(ge2,0,sizeof(ge2));
    int tot=0;
    int now=x;
    while(now){
        wei[++tot]=now%k;
        now/=k;
    }
    reverse(wei+1,wei+tot+1);
    ge1[0][0][0][0]=1;
    for(int i=1;i<tot;i++){
        for(int j=1;j<k;j++)dp[i][1][j][0]=i*j,ge1[i][1][j][0]=1;
        for(int j=2;j<=i;j++){
            for(int a=0;a<=228;a++){
                for(int b=0;b<=a;b++){
                    int now=a-b;
                    if(now>=k)continue;
                    if(!ge1[i][j-1][b][0])continue;
                    dp[i][j][a][0]+=dp[i][j-1][b][0]+now*(i+1-j)*ge1[i][j-1][b][0];
                    ge1[i][j][a][0]+=ge1[i][j-1][b][0];
                }
            }
        }
    }
    ge2[0][0]=1;
    for(int i=0;i<k;i++)g[1][i]=i*2,ge2[1][i]=1;
    for(int i=2;i<=tot;i++){
        for(int j=0;j<=228;j++){
            for(int a=0;a<=j;a++){
                int now=j-a;
                if(now>=k)continue;
                if(!ge2[i-1][a])continue;
                g[i][j]+=g[i-1][a]+now*(i+1)*ge2[i-1][a];
                ge2[i][j]+=ge2[i-1][a];
            }
        }
    }
    int sum=0;
    for(int i=1;i<tot;i++){
        for(int j=0;j<=i*k;j++){
            int lim=j/2;
            if(j%2)lim++;
            for(int a=1;a<=i;a++){
                for(int b=lim;b<=j;b++){
                    for(int c=0;c<=min(k-1,b);c++){
                        if(b-c>=lim)continue;
                        for(int d=0;d<k;d++){
                            if(a==i&&d)continue;
                            if(b+d>j)continue;
                            int JJ=i-a-1;
                            if(JJ==-1)JJ=0;
                            int num=dp[a-1][a-1][b-c][0]*ge2[JJ][j-b-d]+ge1[a-1][a-1][b-c][0]*g[JJ][j-b-d]+ge1[a-1][a-1][b-c][0]*ge2[JJ][j-b-d]*d;
                            sum+=num;
                        }
                    }
                }
            }
        }
    }
    //上面这个部分是考虑长度小于上限的情况
    memset(dp,0,sizeof(dp));
    memset(ge1,0,sizeof(ge1));
    memset(ggg,0,sizeof(ggg));
    ge1[tot][0][0][0]=1;
    for(int i=1;i<wei[1];i++){
        dp[tot][1][i][0]=i*tot;
        ge1[tot][1][i][0]=1;
    }
    dp[tot][1][wei[1]][1]=wei[1]*tot;
    ge1[tot][1][wei[1]][1]=1;
    for(int i=2;i<=tot;i++){
        for(int j=0;j<=228;j++){
            for(int a=0;a<=j;a++){
                if(j-a>=k)continue;
                int now=j-a;
                if(now>wei[i]){
                    if(ge1[tot][i-1][a][0]){
                        dp[tot][i][j][0]+=dp[tot][i-1][a][0]+ge1[tot][i-1][a][0]*(tot+1-i)*now;
                        ge1[tot][i][j][0]+=ge1[tot][i-1][a][0];
                    }
                }
                else if(now==wei[i]){
                    if(ge1[tot][i-1][a][0]){
                        dp[tot][i][j][0]+=dp[tot][i-1][a][0]+ge1[tot][i-1][a][0]*(tot+1-i)*now;
                        ge1[tot][i][j][0]+=ge1[tot][i-1][a][0];
                    }
                    if(ge1[tot][i-1][a][1]){
                        dp[tot][i][j][1]+=dp[tot][i-1][a][1]+ge1[tot][i-1][a][1]*(tot+1-i)*now;
                        ge1[tot][i][j][1]+=ge1[tot][i-1][a][1];
                    }
                }
                else{
                    if(ge1[tot][i-1][a][0]){
                        dp[tot][i][j][0]+=dp[tot][i-1][a][0]+ge1[tot][i-1][a][0]*(tot+1-i)*now;
                        ge1[tot][i][j][0]+=ge1[tot][i-1][a][0];
                    }
                    if(ge1[tot][i-1][a][1]){
                        dp[tot][i][j][0]+=dp[tot][i-1][a][1]+ge1[tot][i-1][a][1]*(tot+1-i)*now;
                        ge1[tot][i][j][0]+=ge1[tot][i-1][a][1];
                    }
                }
            }
        }
    }
    for(int i=0;i<=tot*k;i++){
        int lim=i/2;
        if(i%2)lim++;
        for(int j=1;j<=tot;j++){
            for(int a=lim;a<=i;a++){
                for(int b=0;b<=min(k-1,a);b++){
                    if(a-b>=lim)continue;
                    for(int c=0;c<k;c++){
                        if(j==1&&(b>wei[1]||(b==wei[1]&&c>=wei[2])))continue;
                        if(j==tot&&c)continue;
                        if(a+c>i)continue;
                        if(b>wei[j]||(b==wei[j]&&c>=wei[j+1])){
                            int JJ=tot-j-1;
                            if(JJ==-1)JJ=0;
                            int NN=ge1[tot][j-1][a-b][0]*(tot+1-j)*(a-b);
                            if(j==1)NN=0;
                            int num=(dp[tot][j-1][a-b][0]-NN)*ge2[JJ][i-a-c]+ge1[tot][j-1][a-b][0]*g[JJ][i-a-c]+ge1[tot][j-1][a-b][0]*ge2[JJ][i-a-c]*c;
                            sum+=num;
                        }
                        else{
                            int JJ=tot-j-1;
                            if(JJ==-1)JJ=0;
                            int NN=(ge1[tot][j-1][a-b][0]+ge1[tot][j-1][a-b][1])*(tot+1-j)*(a-b);
                            if(j==1)NN=0;
                            int num=(dp[tot][j-1][a-b][0]+dp[tot][j-1][a-b][1]-NN)*ge2[JJ][i-a-c]+(ge1[tot][j-1][a-b][0]+ge1[tot][j-1][a-b][1])*g[JJ][i-a-c]+(ge1[tot][j-1][a-b][0]+ge1[tot][j-1][a-b][1])*ge2[JJ][i-a-c]*c;
                            sum+=num;
                        }
                    }
                }
            }
        }
    }
    memset(ge3,0,sizeof(ge3));
    ge3[tot+1][0][0][0]=1;
    for(int i=1;i<=tot;i++){
        for(int j=0;j<wei[i];j++){
            ggg[i][1][j][0]=2*j;
            ge3[i][1][j][0]=1;
        }
        ggg[i][1][wei[i]][1]=2*wei[i];
        ge3[i][1][wei[i]][1]=1;
        for(int j=2;j<=tot-i+1;j++){
            for(int a=0;a<=228;a++){
                for(int b=0;b<=a;b++){
                    int now=a-b;
                    if(now>=k)continue;
                    if(now>wei[i+j-1]){
                        if(ge3[i][j-1][b][0]){
                            ggg[i][j][a][0]+=ggg[i][j-1][b][0]+now*(j+1)*ge3[i][j-1][b][0];
                            ge3[i][j][a][0]+=ge3[i][j-1][b][0];
                        }
                    }
                    else if(now==wei[i+j-1]){
                        if(ge3[i][j-1][b][0]){
                            ggg[i][j][a][0]+=ggg[i][j-1][b][0]+now*(j+1)*ge3[i][j-1][b][0];
                            ge3[i][j][a][0]+=ge3[i][j-1][b][0];
                        }
                        if(ge3[i][j-1][b][1]){
                            ggg[i][j][a][1]+=ggg[i][j-1][b][1]+now*(j+1)*ge3[i][j-1][b][1];
                            ge3[i][j][a][1]+=ge3[i][j-1][b][1];
                        }
                    }
                    else{
                        if(ge3[i][j-1][b][0]){
                            ggg[i][j][a][0]+=ggg[i][j-1][b][0]+now*(j+1)*ge3[i][j-1][b][0];
                            ge3[i][j][a][0]+=ge3[i][j-1][b][0];
                        }
                        if(ge3[i][j-1][b][1]){
                            ggg[i][j][a][0]+=ggg[i][j-1][b][1]+now*(j+1)*ge3[i][j-1][b][1];
                            ge3[i][j][a][0]+=ge3[i][j-1][b][1];
                        }
                    }
                }
            }
        }
    }
    for(int i=0;i<=tot*k;i++){
        int lim=i/2;
        if(i%2)lim++;
        for(int j=1;j<=tot;j++){
            for(int a=lim;a<=i;a++){
                for(int b=0;b<=min(k-1,a);b++){
                    if(a-b>=lim)continue;
                    for(int c=0;c<k;c++){
                        if(j==1&&(b>wei[1]||(b==wei[1]&&c>wei[2])))continue;
                        if(j==tot&&c)continue;
                        if(a+c>i)continue;
                        if(b==wei[j]&&c==wei[j+1]){
                            int JJ=tot-j-1;
                            if(JJ==-1)JJ=0;
                            int SS=ge1[tot][j-1][a-b][1];
                            if(j==1&&a==b)SS=1;
                            int NN=SS*(tot+1-j)*(a-b);
                            if(j==1)NN=0;
                            int NNN=ge3[j+2][tot-j-1][i-a-c][0]+ge3[j+2][tot-j-1][i-a-c][1];
                            if(j==tot&&i==a+c)NNN=1;
                            int num=(dp[tot][j-1][a-b][1]-NN)*(NNN)+SS*(ggg[j+2][tot-j-1][i-a-c][0]+ggg[j+2][tot-j-1][i-a-c][1])+SS*(NNN)*c;
                            sum+=num;
                        }
                    }
                }
            }
        }
    }
    //上面这个部分是考虑长度等于上限的情况
    return sum;
}

signed main(){
    int l,r,k;
    cin>>l>>r>>k;
    cout<<get(r,k)-get(l-1,k);
    return 0;
}
```
