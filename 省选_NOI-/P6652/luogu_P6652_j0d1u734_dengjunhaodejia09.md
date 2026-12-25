考试想出正解，没时间写了，最后写暴力文件写错了，惨遭垫底。

考虑如何将整体变为目标，设 $ dp_{l,r} $ 表示将 0 到 l 和 r 到 n+1 全部清空的最小代价。再设 $ dp1_{l,r} $ 表示 l 到 r 前缀一步最多删到哪儿，$ dp2_{l,r} $ 表示 l 到 r 后缀一步最多删到哪儿，这个直接用 kmp 即可，枚举左端点，右端点不断往后移，用 kmp 和 P2375 的经典 trick 即可求出 $ dp1_{l,r} $，$ dp2_{l,r} $ 同理。

最后，我们来求 $ dp_{l,r} $ ，考虑当前 $ dp_{l,r} $ 去往后能更新到哪。即是删掉前缀或后缀，直接调用之前求出的两个数组，若是删掉的比最远小，那么一定是可以删的。接下来的更新，便是对于一个固定的 l 或 r ，另一维是一个区间，对一个数取 min，用 deque 维护即可。

求出以上数组后，答案就很好求了。

```cpp
#include <bits/stdc++.h>
using namespace std;
short dp1[5505][5505],dp2[5505][5505];
int Nxt[5505];
short Dp[5505][5505];
deque<pair<short,short> > q[5505],qq[5505];
int main(){
    string S;
    cin>>S;
    int n=S.size();
    S=" "+S;
    string T;
    cin>>T;
    int m=T.size();
    T=" "+T;
    for(int l=1;l<=n;l++){
        short j=l-1;
        Nxt[l-1]=l-1;
        for(int r=l;r<=n;r++){
            if(l==r){
                Nxt[r]=l-1;
            }else{
                while(j!=l-1 && S[j+1]!=S[r]){
                    j=Nxt[j];
                }
                if(S[j+1]==S[r]){
                    j++;
                }
                Nxt[r]=j;
            }
        }
        j=l-1;
        for(int r=l;r<=n;r++){
            if(l==r){
                dp1[l][r]=l-1;
            }else{
                while(j!=l-1 && S[j+1]!=S[r]){
                    j=Nxt[j];
                }
                if(S[j+1]==S[r]){
                    j++;
                }
                while((j-l+1)*2>(r-l+1)){
                    j=Nxt[j];
                }
                dp1[l][r]=max(dp1[l][r-1],j);
            }
        }
        memset(Nxt,0,sizeof(Nxt));
    }
    for(int r=1;r<=n;r++){
        Nxt[r]=r+1;
        short j=r+1;
        for(int l=r;l>=1;l--){
            if(l==r){
                Nxt[l]=r+1;
            }else{
                while(j!=r+1 && S[j-1]!=S[l]){
                    j=Nxt[j];
                }
                if(S[j-1]==S[l]){
                    j--;
                }
                Nxt[l]=j;
            }
        }
        j=r+1;
        for(int l=r;l>=1;l--){
            if(l==r){
                dp2[l][r]=r+1;
            }else{
                while(j!=r+1 && S[j-1]!=S[l]){
                    j=Nxt[j];
                }
                if(S[j-1]==S[l]){
                    j--;
                }
                while((r-j+1)*2>(r-l+1)){
                    j=Nxt[j];
                }
                dp2[l][r]=min(dp2[l+1][r],j);
            }
        }
        memset(Nxt,0,sizeof(Nxt));
    }
    for(int i=0;i<=n+1;i++){
        for(int j=0;j<=n+1;j++){
            Dp[i][j]=SHRT_MAX;
        }
    }
    Dp[0][n+1]=0;
    qq[0].push_back(make_pair(n+1,0));
    q[n+1].push_back(make_pair(0,0));
    for(int l=0;l<=n;l++){
        for(int r=n+1;r>l;r--){
            while(qq[l].size() && qq[l].front().first>r){
                qq[l].pop_front();
            }
            if(qq[l].size()){
                Dp[l][r]=min(Dp[l][r],qq[l].front().second);
            }
            while(q[r].size() && q[r].front().first<l){
                q[r].pop_front();
            }
            if(q[r].size()){
                Dp[l][r]=min(Dp[l][r],q[r].front().second);
            }
            if(Dp[l][r]==SHRT_MAX)continue;
            int L=l+1,R=r-1;
            if(L<=R){
                int id1=dp1[L][R];
                int id2=dp2[L][R];
                if(q[r].size() && q[r].back().first>=id1 && q[r].back().second<=Dp[l][r]+1){

                }else{
                    while(q[r].size() && id1>=q[r].back().first && Dp[l][r]+1<=q[r].back().second)q[r].pop_back();
                    q[r].push_back(make_pair(id1,Dp[l][r]+1));
                }
                if(qq[l].size() && qq[l].back().first<=id2 && qq[l].back().second<=Dp[l][r]+1){

                }else{
                    while(qq[l].size() && id2<=qq[l].back().first && Dp[l][r]+1<=qq[l].back().second)qq[l].pop_back();
                    qq[l].push_back(make_pair(id2,Dp[l][r]+1));
                }
            }
        }
    }
    short Min=SHRT_MAX;
    for(int i=1;i<=n;i++){
        int pi=0;
        for(int j=i;j<=n;j++){
            if(S[j]==T[pi+1]){
                pi++;
            }else{
                break;
            }
            if(pi==m){
                break;
            }
        }
        if(pi==m){
            Min=min(Min,Dp[i-1][i+m]);
        }
    }
    if(Min==SHRT_MAX){
        cout<<-1;
        return 0;
    }
    cout<<Min;
    return 0;
}
```
