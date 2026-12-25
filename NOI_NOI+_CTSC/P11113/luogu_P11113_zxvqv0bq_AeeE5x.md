## 前言

赛时距离正解只差半步。

## Description

给定一个 $n\times m$ 的矩阵，上面有若干个写着字母的方块，有若干次操作，每次操作指定一个特定方向，把所有方块朝这个方向移动到头。问操作结束后的矩阵。

说人话就是按 2048 的移动方式进行移动，输出所有操作结束后的局面。

## Solution

不难写出一个 $O(\sum nmq)$ 的暴力。

我们注意到在一个操作序列中，可能有非常多的操作都是无用的，例如：

- `LR`、`LL`、`RL`、`RR` 等，此时只有第二个操作有用。
- `LUL`、`RUR`、`LDL`、`RDR` 等，此时第三个操作不会造成任何影响。

根据上述规则，我们可以将原本非常长的操作序列精简。

尝试构造一个精简后的操作序列：

- 不存在相邻且方向相同或相反的操作。

因此操作序列一定形如 `ABABABABAB`，其中 `A` 为 `L` 和 `R` 其一，`B` 为 `U` 和 `D` 其一。

- 不存在间隔一个操作且相同的操作。

此时只考虑左右移动操作，不难发现一定形如：`L_R_L_R_L_R_`。上下操作同理。

不难发现整个操作序列都是同一组操作在不停重复。

---

考虑每一组如何计算。

手玩一会就能发现，进行一组操作之后，所有方块组成的形状是不变的，但是方块间的位置会发生变化。

这启示我们对每个位置记录进行若干次操作后所到达的位置。

如果你手玩得足够细致，你就能注意到，对于一个方块的四次操作，等价于交替对每一行、每一列翻转。

所以我们记录若干组操作后的位置，倍增处理即可。

## Coding

```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3f
using namespace std;

int n,m;
vector<vector<int> > a;
string s,t;

vector<int> vec;

void moveL(){
    for(int row=1;row<=n;row++){
        for(int i=1;i<=m;i++) if(a[row][i]) vec.push_back(a[row][i]),a[row][i]=0;
        for(int i=1;i<=m&&(i-1)<(int)vec.size();i++) a[row][i]=vec[i-1];
        vec.clear();
    }
}

void moveR(){
    for(int row=1;row<=n;row++){
        for(int i=m;i>=1;i--) if(a[row][i]) vec.push_back(a[row][i]),a[row][i]=0;
        for(int i=m;i>=1&&(m-i)<(int)vec.size();i--) a[row][i]=vec[m-i];
        vec.clear();
    }
}

void moveU(){
    for(int col=1;col<=m;col++){
        for(int i=1;i<=n;i++) if(a[i][col]) vec.push_back(a[i][col]),a[i][col]=0;
        for(int i=1;i<=n&&(i-1)<(int)vec.size();i++) a[i][col]=vec[i-1];
        vec.clear();
    }
}

void moveD(){
    for(int col=1;col<=m;col++){
        for(int i=n;i>=1;i--) if(a[i][col]) vec.push_back(a[i][col]),a[i][col]=0;
        for(int i=n;i>=1&&(n-i)<(int)vec.size();i--) a[i][col]=vec[n-i];
        vec.clear();
    }
}

int rows[1000010][2],cols[1000010][2];

int getid(int i,int j){return (i-1)*m+j;}
int getx(int id){return (id-1)/m+1;}
int gety(int id){return (id%m==0?m:id%m);}

int fa[22][1000010];

int getv(int x,int y){
    for(int i=21;i>=0;i--) if(y&(1<<i)) x=fa[i][x];
    return x;
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    
    int T;cin>>T;
    while(T--){
        cin>>n>>m;
        a.resize(n+1,vector<int>(m+1,0));

        for(int i=1;i<=n;i++){
            for(int j=1;j<=m;j++){
                char c;cin>>c;
                if(c=='.') a[i][j]=0;
                else a[i][j]=(c-'a'+1);
            }
        }
        cin>>s;

        t.clear();
        for(int i=0;i<(int)s.length();i++){
            while((int)t.length()>0&&(t.back()=='L'||t.back()=='R')==(s[i]=='L'||s[i]=='R')) t.pop_back(); // 如果是同向操作则弹出
            if((int)t.length()<2||t[t.length()-2]!=s[i]) t+=s[i]; // 如果不存在和当前操作间隔一个且相等的操作则插入
        }

        if(t.length()<=8){ // 长度过短时暴力计算
            for(char c:t){
                if(c=='L') moveL();
                else if(c=='R') moveR();
                else if(c=='U') moveU();
                else if(c=='D') moveD();
            }
            for(int i=1;i<=n;i++){
                for(int j=1;j<=m;j++){
                    if(!a[i][j]) cout<<'.';
                    else cout<<char(a[i][j]+'a'-1);
                }
                cout<<'\n';
            }
        }else{
            int od=t.length()%4+4; // 分成 xxx(abcd)(abcd)... 加四是为了保证倍增优化时所有方块都在角上
            for(int i=0;i<od;i++){
                char c=t[i];
                if(c=='L') moveL();
                else if(c=='R') moveR();
                else if(c=='U') moveU();
                else if(c=='D') moveD();
            }

            for(int row=1;row<=n;row++){
                rows[row][0]=rows[row][1]=0;
                for(int i=1;i<=m;i++){
                    if(!a[row][i]) continue;
                    if(!rows[row][0]) rows[row][0]=i;
                    rows[row][1]=i;
                }
            } // 每行第一次和最后一次出现方块的位置（一定是一个区间）

            for(int col=1;col<=m;col++){
                cols[col][0]=cols[col][1]=0;
                for(int i=1;i<=n;i++){
                    if(!a[i][col]) continue;
                    if(!cols[col][0]) cols[col][0]=i;
                    cols[col][1]=i;
                }
            } // 每列第一次和最后一次出现方块的位置

            if(t[od]=='L'||t[od]=='R'){
                for(int i=1;i<=n;i++){
                    for(int j=1;j<=m;j++){
                        if(!a[i][j]) continue;
                        int x=i,y=j;
                        y=rows[x][1]+rows[x][0]-y; // 交替翻转行与列
                        x=cols[y][1]+cols[y][0]-x;
                        y=rows[x][1]+rows[x][0]-y;
                        x=cols[y][1]+cols[y][0]-x;
                        fa[0][getid(x,y)]=getid(i,j);
                    }
                }
            }else{ // 另一种可能情况
                for(int i=1;i<=n;i++){
                    for(int j=1;j<=m;j++){
                        if(!a[i][j]) continue;
                        int x=i,y=j;
                        x=cols[y][1]+cols[y][0]-x;
                        y=rows[x][1]+rows[x][0]-y;
                        x=cols[y][1]+cols[y][0]-x;
                        y=rows[x][1]+rows[x][0]-y;
                        fa[0][getid(x,y)]=getid(i,j);
                    }
                }
            }
            for(int j=1;j<=21;j++) for(int i=1;i<=n*m;i++) fa[j][i]=fa[j-1][fa[j-1][i]];

            int times=(t.length()-od)/4;
            for(int i=1;i<=n;i++){
                for(int j=1;j<=m;j++){
                    if(!a[i][j]) cout<<'.';
                    else{
                        int w=getv(getid(i,j),times);
                        int x=getx(w);
                        int y=gety(w);
                        cout<<char(a[x][y]+'a'-1);
                    }
                }
                cout<<'\n';
            }
        }
    }
    
    # ifdef TakanashiHoshino
    cerr<<"\nUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\n";
    # endif
    return 0;
}
```
