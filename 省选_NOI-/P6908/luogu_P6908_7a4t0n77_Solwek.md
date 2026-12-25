很难啊，做了快 20min 才会，为什么只有青。

起手按照串长排序，那么就一定是按顺序选子序列。

我们最后要求合法性，考虑我们如果知道了任意两个串之间的子序列关系（即某个串是不是另一个串的子序列）那就随便做了，但是事实上这个东西很难做，单次 check 可以通过子序列自动机做到线性，但是也优化不了了。

不妨先把 dp 转移写出来。套路地，我们设 $f_{i,0/1}$ 表示考虑了前 $i$ 个串，第 $i$ 个串和第 $i-1$ 个串是不是同种颜色是否可行。

$f_{i,0}$ 只需要判断 $i-1$ 是否是 $i$ 的子序列即可，这样的 check 只有 $O(n)$ 次，所以暴力判就行。

$f_{i,1}$ 的转移考虑向前枚举第一个和 $i$ 同色的 $j$，那么需要满足两件事情，第一个就是 $j$ 是 $i$ 的子序列，第二个就是 $j+1\sim i-1$ 一直是子序列关系（后文设满足这个条件的最小的 $j$ 为 $k$），那么就可以从 $f_{j+1,1}$ 转移到 $f_{i,1}$。但是暴力判是 $O(n^3)$ 的，那么考虑发现一些性质。

如果 $i-1$ 是 $i$ 的子序列，因为子序列是能传递的，所以 $j$ 是 $i$ 的子序列在 $j\ge k+1$ 时都是成立的，只有在 $j=k$ 时可能不成立，所以只要判 $1$ 次即可，总共就是 $O(n)$ 次。

如果 $i-1$ 不是 $i$ 的子序列，那么一个子序列连续段只会在这个连续段下一个位置被算到，直接暴力判均摊下来还是只要判 $O(n)$ 次。

构造只需要记一下从哪里转移过来即可，其它细节和 dp 差不多。

所以我们只需要判 $O(n)$ 次一个串是不是另一个串的子序列即可，总时间复杂度 $O(n^2|\Sigma|)$，带字符集是因为要子序列自动机。

:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=5010;
char s[N][N],t[N];
int len[N],pos[N],nxt[N][N][3];
int plst[3],a[N][N],vis[N];
bool cmp(int x,int y){
    return len[x]<len[y];
}
bool check(int x,int y){
    if(!x)return 1;
    int p=0;
    for(int i=1;i<=len[x];i++){
        p=nxt[y][p][a[x][i]];
        if(p>len[y])return 0;
    }  
    return 1;
}
int f[N][2],col[N];
pair<int,int>lst[N][2];
void solve(int x,int y,int fg){
    if(!x)return;
    if(!fg)col[x]=1;
    else{
        if(y==1){
            for(int i=lst[x][y].first;i<x;i++)
                col[i]=1;
        }
    }
    solve(lst[x][y].first,lst[x][y].second,fg^(y==1));
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int n;
    cin>>n;
    cin>>s[n+1]+1;
    for(int i=1;i<=n;i++){
        cin>>s[i]+1;  
    }
    for(int i=1;i<=n+1;i++){
        len[i]=strlen(s[i]+1);
        pos[i]=i;
        for(int j=1;j<=len[i];j++){
            if(s[i][j]=='A')a[i][j]=0;
            else if(s[i][j]=='C')a[i][j]=1;
            else a[i][j]=2;
        }
        plst[0]=plst[1]=plst[2]=len[i]+1;
        for(int j=len[i];j>=0;j--){
            for(int k=0;k<3;k++)nxt[i][j][k]=plst[k];
            plst[a[i][j]]=j;
        }
    }
    sort(pos+1,pos+n+1,cmp);
    int qwq=1;
    for(int i=1;i<=n;i++){
        vis[i]=check(pos[i-1],pos[i]);
        qwq&=vis[i];
    }
    if(!check(pos[n],n+1)){
        cout<<"impossible\n";
        return 0;
    }
    if(qwq){
        cout<<n<<' '<<0<<'\n';
        for(int i=1;i<=n;i++){
            cout<<s[pos[i]]+1<<'\n';
        }
        return 0;
    }
    f[0][0]=f[0][1]=1;
    f[1][0]=f[1][1]=1;
    for(int i=2;i<=n;i++){
        f[i][0]=(f[i-1][0]|f[i-1][1])&vis[i];
        if(f[i][0]){
            if(f[i-1][0])lst[i][0]={i-1,0};
            else lst[i][0]={i-1,1};
        }
        if(vis[i]){
            int k=i;
            while(vis[k])k--;
            for(int j=k;j<i;j++){
                int fg=(j>k?1:check(pos[j-1],pos[i]));
                f[i][1]|=(fg&f[j][1]);
                if(fg&f[j][1])lst[i][1]={j,1};
            }
        }else{
            int k=i-1;
            while(vis[k])k--;
            for(int j=k;j<i;j++){
                int fg=check(pos[j-1],pos[i]);
                f[i][1]|=(fg&f[j][1]);
                if(fg&f[j][1])lst[i][1]={j,1};
            }
        }
    }
    for(int i=n-1;i>=1;i--){
        int fg=check(pos[i],n+1);
        if(fg){
            for(int j=i;j>=1;j--){
                int awa=0;
                if(vis[i+1])awa=vis[j];
                else awa=check(pos[j-1],pos[i+1]);
                if(f[j][1]&&awa){
                    solve(j,1,0);
                    for(int k=j;k<=i;k++)col[k]=1;
                    int cnt=0;
                    for(int k=1;k<=n;k++)cnt+=col[k];
                    cout<<cnt<<' '<<n-cnt<<'\n';
                    for(int k=1;k<=n;k++){
                        if(col[k])cout<<s[pos[k]]+1<<'\n';
                    }
                    for(int k=1;k<=n;k++){
                        if(!col[k])cout<<s[pos[k]]+1<<'\n';
                    }      
                    return 0;
                }    
                if(!vis[j])break;  
            }     
        }
        if(!vis[i+1])break;
    }
    cout<<"impossible\n";
    return 0;
}
```
:::
