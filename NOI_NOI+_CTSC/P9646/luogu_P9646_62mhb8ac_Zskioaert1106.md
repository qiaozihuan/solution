题目传送门：[P9646 [SNCPC2019] Paper-cutting](https://www.luogu.com.cn/problem/P9646)

### 题目分析

可以先看弱化版 [P8131](https://www.luogu.com.cn/problem/P8131)，本题相当于在此基础上从两个维度考虑。

不难注意到如能对折，则另一个维度上一定是完全相等的，因此分开考虑完全不成问题。

原题的解法就是先从一侧考虑，对每个回文半径达到左边界的回文串，将左边界移动到该回文中心，可以证明先折哪边无影响，因此确定左边界后再更新一遍回文半径（不能超过左边界），如法炮制右边界。

对本题，我们存储两个字符串数组 $s_{1,1 \sim n},s_{2,1 \sim n}$，分别对原 $\texttt{01}$ 数组横着存、竖着存，然后视一个串为一个字符，跑 $n$ 和 $m$ 的 Manacher。

然后我们得到 $l_1,r_1,l_2,r_2$ 组成的矩形，DFS 找连通块即可。多测就不要 memset 了，可以用 vector。

### 代码实现

```cpp
int T,n,m,ans,d1[N],d2[N];
int l1,r1,l2,r2;
string s1[N],s2[N];
vector<bool>vis[N];
void dfs(int i,int j){
    if(i<l1||i>r1||j<l2||j>r2)return;
    if(s1[i][j]=='1')return;
    if(vis[i][j])return;
    vis[i][j]=1;
    dfs(i+1,j),dfs(i-1,j),dfs(i,j+1),dfs(i,j-1);
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>T;
    while(T--){
        cin>>n>>m;
        for(int i=0;i<n;i++)
            for(int j=m;j--;)vis[i].push_back(0);
        for(int i=0;i<n;i++)d1[i]=0;
        for(int i=0;i<m;i++)d2[i]=0,s2[i]="";
        for(int i=0;i<n;i++){
            cin>>s1[i];
            for(int j=0;j<m;j++)s2[j].push_back(s1[i][j]);
        }
        for(int i=1,l,r=0;i<n;i++){
            if(i<=r)d1[i]=min(d1[l+r-i],r-i+1);
            while(i-d1[i]&&i+d1[i]<n&&s1[i-d1[i]-1]==s1[i+d1[i]])d1[i]++;
            if(i+d1[i]-1>r)l=i-d1[i]+1,r=i+d1[i]-1;
        }
        for(int i=1,l,r=0;i<m;i++){
            if(i<=r)d2[i]=min(d2[l+r-i],r-i+1);
            while(i-d2[i]&&i+d2[i]<m&&s2[i-d2[i]-1]==s2[i+d2[i]])d2[i]++;
            if(i+d2[i]-1>r)l=i-d2[i]+1,r=i+d2[i]-1;
        }
        l1=l2=0,r1=n-1,r2=m-1;
        for(int i=1;i<n;i++)
            if(i-d1[i]<=l1)l1=i;
        for(int i=n-1;i;i--){
            if(i-d1[i]<l1)d1[i]=i-l1;
            if(i+d1[i]-1>=r1)r1=i-1;
        }
        for(int i=1;i<m;i++)
            if(i-d2[i]<=l2)l2=i;
        for(int i=m-1;i;i--){
            if(i-d2[i]<l2)d2[i]=i-l2;
            if(i+d2[i]-1>=r2)r2=i-1;
        }
        for(int i=l1;i<=r1;i++){
            for(int j=l2;j<=r2;j++){
                if(s1[i][j]=='1')continue;
                if(vis[i][j])continue;
                dfs(i,j);
                ans++;
            }
        }
        cout<<ans<<'\n';
        for(int i=0;i<n;i++)vis[i].clear();
        ans=0;
    }
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/282274062)。
