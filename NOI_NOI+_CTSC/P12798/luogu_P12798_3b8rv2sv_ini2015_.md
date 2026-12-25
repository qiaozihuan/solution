不是这好搞笑啊，第一次看到这种交互题。

你发现我们总共的情况非常少，只有 $5982$ 种，考虑把所有情况都考虑一遍，建一棵操作树出来。

那你肯定不能直接搜索哪种情况树高最低，但是你有一个非常显然的想法是，我们每次询问会把当前的集合划分成 $10$ 份，我们选择一个询问，使得这 $10$ 份中大小最大的那个最小，这样直观感知就非常对啊。

然后实际上这个也确实是对的，我们预处理的复杂度就是 $O(nmk)$ 的，其中 $n=20000,m=5982,k=10$。

后面每次询问，跟着搜索树走即可。
::::info[code]
```
const int N=2e5+5,inf=1e9+7,K=5982;
int n,m,T;
int a[5988][20003];
void init(){
    a[0][0]=1;
    for(int i=1;i<=K;i++){
        for(int j=0;j<=20001;j++)a[i][j]=a[i-1][j]*i;
        for(int j=0;j<=20001;j++)if(a[i][j]>=10){
            a[i][j+1]+=a[i][j]/10;
            a[i][j]%=10;
        }
    }
}
int tr[N][10],q[N],lf[N];
int idx;
int dfs(vector<int> S){
    if(S.empty())return 0;
    int u=++idx;
    if(S.size()==1){lf[u]=S[0]; return u;}
    int mx=inf;
    for(int w=0;w<=K;w++){
        int c[10]={},mt=0;
        for(int i:S)c[a[i][w]]++;
        for(int i=0;i<10;i++)chkmax(mt,c[i]);
        if(mt<mx)q[u]=w,mx=mt;
    }
    vector<int> _S[10];
    for(int i:S){
        _S[a[i][q[u]]].pb(i);
    }
    for(int i=0;i<10;i++)tr[u][i]=dfs(_S[i]);
    return u;    
}
void search(){
    vector<int> U;
    for(int i=1;i<=K;i++)U.pb(i);
    dfs(U);
}
void solve(){
    int u=1;
    while(1){
        if(lf[u]){
            cout<<"! "<<lf[u]<<endl;
            string s; cin>>s;
            if(s=="NO")assert(0);
            return ;
        }
        cout<<"? "<<q[u]<<endl;
        int w; cin>>w;
        u=tr[u][w];
    }
}
int main(){
    init(); search();
    cin>>T;
    while(T--)solve();
    return 0;
}
//  Think twice,code once
```
::::
