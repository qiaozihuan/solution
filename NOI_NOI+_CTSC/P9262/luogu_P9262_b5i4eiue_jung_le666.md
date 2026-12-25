玩过 2048 的人可能会感觉很熟悉。  

## 思路

我们可以很快找到几个性质。  
1. 如果左右或者上下反复横跳（竖跳）的话，可以只保留最后一次。应为可以把沿着该方向把网格切成条，每一条独立且每一条之内方格不会换序，所以只有最后一次有用。
2. 在左右一次和上下一次之后，一定会肘到角落。
3. 如果肘到角落，那么撞墙是没用的。

利用这三个性质，我们可以把操作分为 5 部分（可以更少，但是无所谓）。  
可以分为：左右走，上下走，左右走，转整圈，零散的几步（不超过 4 因为这样就转满一圈）。每一块都可能为空。也无所谓。

我们可以轻松做到 $O(nm)$ 进行一次倾斜。双指针即可。  
```cpp line-numbers
//以向上举例，其他类似
void up(){
    for(int i=1,l,r;i<=m;i++){
        for(l=r=1;r<=n;){
            while(l<=n && tabl[l][i]){
                l++;
            }
            r=max(l,r);
            while(r<=n && !tabl[r][i]){
                r++;
            }
            if(l<=n && r<=n)swap(tabl[l][i],tabl[r][i]);
        }
    }
}
```
这样，前三部分以及零散的几步就做完了。

问题转换为转一整圈怎么做。  
我们观察到一个结论：转一圈后，忽略颜色和编号，形状不变。  
证明简单，但可以感性理解。
:::info[完全画蛇添足的证明]
在进行一次反转之后，已经靠在角落里，所以每个方向均为一个前缀，且长度越来越小。  
然后倾斜时，像刚才一样拆成几条，每条的方格数都不变，且从前缀变成了后缀。因此，每一条都是轴对称的。因此整体轴对称。  
然后你四个方向都轴对称一遍，发现轴对称相互抵消成了滚木。因此形状不变。
:::  
然后你发现，在这个形状里的每个方格，都换到了另一个地方，且原来的地方有方格填回来。换言之，形成置换。于是你的方格的变换是成若干个环的。  
在环上的变换是简单的，于是做完了。

## code

写了 6kb，码力 up。可能有不用分讨的地方分讨了。  
对置换的地方高亮。

```cpp line-numbers lines=183-209
#include <bits/stdc++.h>
#define ll long long
#define db long double
#define mod 1000000007
#define pii pair<ll,ll>
#define vec vector<ll>
using namespace std;

ll max(ll a,ll b){return (a<b?b:a);}
ll min(ll a,ll b){return (a>b?b:a);}

ll ksm(ll a,ll d){
    if(d==0)return 1;
    if(d==1)return a;
    return ksm(a*a%mod,d/2)*((d&1)?a:1)%mod;
}
ll n,m,k,tabl[555][555],now[555][555],tong[255005][2],colo[255005],cnt,tot,temp1=-1,temp2=-1,t2,qaq,pos[555005][2],huan[255005][2],t3,vis[555][555];
char t1,cz[550005],cz2[550005];
void up(){
    for(int i=1,l,r;i<=m;i++){
        for(l=r=1;r<=n;){
            while(l<=n && tabl[l][i]){
                l++;
            }
            r=max(l,r);
            while(r<=n && !tabl[r][i]){
                r++;
            }
            if(l<=n && r<=n)swap(tabl[l][i],tabl[r][i]);
        }
    }
}
void down(){
    for(int i=1,l,r;i<=m;i++){
        for(l=r=n;r>=1;){
            while(l>=1 && tabl[l][i]){
                l--;
            }
            r=min(l,r);
            while(r>=1 && !tabl[r][i]){
                r--;
            }
            if(l>=1 && r>=1)swap(tabl[l][i],tabl[r][i]);
        }
    }
}
void right(){
    for(int i=1,l,r;i<=n;i++){
        for(l=r=m;r>=1;){
            while(l>=1 && tabl[i][l]){
                l--;
            }
            r=min(l,r);
            while(r>=1 && !tabl[i][r]){
                r--;
            }
            if(l>=1 && r>=1)swap(tabl[i][l],tabl[i][r]);
        }
    }
}
void left(){
    for(int i=1,l,r;i<=n;i++){
        for(l=r=1;r<=m;){
            while(l<=m && tabl[i][l]){
                l++;
            }
            r=max(l,r);
            while(r<=m && !tabl[i][r]){
                r++;
            }
            if(l<=m && r<=m)swap(tabl[i][l],tabl[i][r]);
        }
    }
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            cin>>t1;
            if(t1!='.'){
                tabl[i][j]=++cnt;colo[cnt]=(t1=='C'?1:0);
            }
        }
    }
    cin>>k;
    for(int i=1;i<=k;i++){
        cin>>cz2[i];
    }

    tot=1;
    while(tot<=k && (cz2[tot]=='L' || cz2[tot]=='P')){
        tot++;
    }
    if(tot-1 && cz2[tot-1]=='L'){
        left();temp1=0;
    }else if(tot-1 && cz2[tot-1]=='P'){
        right();temp1=1;
    }
    while(tot<=k && (cz2[tot]=='G' || cz2[tot]=='D')){
        tot++;
    }
    if(tot-1 && cz2[tot-1]=='G'){
        up();temp2=0;
    }else if(tot-1 && cz2[tot-1]=='D'){
        down();temp2=1;
    }
    while(tot<=k && (cz2[tot]=='L' || cz2[tot]=='P')){
        tot++;
    }
    if(tot-1 && cz2[tot-1]=='L'){
        left();temp1=0;
    }else if(tot-1 && cz2[tot-1]=='P'){
        right();temp1=1;
    }
    if(tot==k+1){
        for(int i=1;i<=n;i++){
            for(int j=1;j<=m;j++){
                cout<<(tabl[i][j]==0?'.':(colo[tabl[i][j]]?'C':'B'));
            }
            cout<<'\n';
        }
        return 0;
    }
    pos[0][0]=temp1;pos[0][1]=temp2;
    for(qaq=0;tot<=k;tot++){
        if(cz2[tot]=='L'){
            if(pos[qaq][0]==0){continue;}if((qaq && pos[qaq-1][0]==0)){qaq--;continue;}
            qaq++;
            pos[qaq][0]=0;pos[qaq][1]=pos[qaq-1][1];
        }else if(cz2[tot]=='P'){
            if(pos[qaq][0]==1){continue;}if((qaq && pos[qaq-1][0]==1)){qaq--;continue;}
            qaq++;
            pos[qaq][0]=1;pos[qaq][1]=pos[qaq-1][1];
        }else if(cz2[tot]=='G'){
            if(pos[qaq][1]==0){continue;}if((qaq && pos[qaq-1][1]==0)){qaq--;continue;}
            qaq++;
            pos[qaq][1]=0;pos[qaq][0]=pos[qaq-1][0];
        }else{
            if(pos[qaq][1]==1){continue;}if((qaq && pos[qaq-1][1]==1)){qaq--;continue;}
            qaq++;
            pos[qaq][1]=1;pos[qaq][0]=pos[qaq-1][0];
        }
    }
    if(qaq<=7){
        for(int i=0;i<qaq;i++){
            if(pos[i][0]==0 && pos[i+1][0]==1){
                right();
            }else if(pos[i][0]==1 && pos[i+1][0]==0){
                left();
            }else if(pos[i][1]==0 && pos[i+1][1]==1){
                down();
            }else if(pos[i][1]==1 && pos[i+1][1]==0){
                up();
            }
        }
        for(int i=1;i<=n;i++){
            for(int j=1;j<=m;j++){
                cout<<(tabl[i][j]==0?'.':(colo[tabl[i][j]]?'C':'B'));
            }
            cout<<'\n';
        }
        return 0;
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            now[i][j]=tabl[i][j];
        }
    }
    for(int i=0;i<4;i++){
        if(pos[i][0]==0 && pos[i+1][0]==1){
            right();
        }else if(pos[i][0]==1 && pos[i+1][0]==0){
            left();
        }else if(pos[i][1]==0 && pos[i+1][1]==1){
            down();
        }else if(pos[i][1]==1 && pos[i+1][1]==0){
            up();
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(tabl[i][j]){
                tong[tabl[i][j]][0]=i;
                tong[tabl[i][j]][1]=j;
            }
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(!vis[i][j] && now[i][j]){
                t3=0;
                for(int x=i,y=j,w;!vis[x][y];){
                    vis[x][y]=1;
                    huan[t3][0]=x;
                    huan[t3][1]=y;
                    ++t3;
                    w=now[x][y];
                    x=tong[w][0];
                    y=tong[w][1];
                }
                for(int o=0;o<t3;o++){
                    tabl[huan[o][0]][huan[o][1]]=now[huan[(o-qaq/4%t3+t3)%t3][0]][huan[(o-qaq/4%t3+t3)%t3][1]];
                }
            }
        }
    }
    for(int i=qaq/4*4;i<qaq;i++){
        if(pos[i][0]==0 && pos[i+1][0]==1){
            right();
        }else if(pos[i][0]==1 && pos[i+1][0]==0){
            left();
        }else if(pos[i][1]==0 && pos[i+1][1]==1){
            down();
        }else if(pos[i][1]==1 && pos[i+1][1]==0){
            up();
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            cout<<(tabl[i][j]==0?'.':(colo[tabl[i][j]]?'C':'B'));
        }
        cout<<'\n';
    }
    return 0;
}
```
## 后记

感觉要降降降了。
