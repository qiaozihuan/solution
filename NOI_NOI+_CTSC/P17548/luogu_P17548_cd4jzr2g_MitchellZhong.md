# Solution

观察到有向图上天然地想到如果有图就显然可以直接跑拓扑序上 dp。

所以说交互的话就可以算出 dp 的转移前缀然后输出然后做完。

我们可以对 $[1,n]$ 进行 CDQ 分治。

首先递归左区间，完成后左半区间的所有点的最长路 $f$ 和 $pre$。

然后考虑左区间转移右区间。

首先考虑左白 $\rightarrow$ 右黑。

将左边的白点按 $f$ 从大到小排序，对于右边的每个黑点 $b$，我们在候选白点前缀中二分。因为集合前缀有边具有单调性，所以只需先用 $1$ 次询问判断是否有边，若有边则在分治区间中查找第 $1$ 个邻居。

现在你使用了约 $\log$ 次调用，题目限制真是太垃圾了！

再考虑左黑 $\rightarrow$ 右白。

显然还是先排序，对于当前的黑点 $b$，右侧所有可以被他更新的点记为一个数组，比如说叫做 $v$。

先用 $1$ 次询问测试是否有边，若有边则分治查找所有连接的白点。因为黑点按 $f$ 降序考虑，一旦某个白点 $w$ 被当前的黑点 $b$ 连上，它的值就被更新为当前区间内可能的最大值 $f[b]+1$。后续更小 $f$ 的黑点绝不可能给它带来更优解，该白点可以直接从后续待考虑集合中永久变成滚木。

这样每个白点在当前 cdq 深度至多被找到一次。

开心，然后递归右边。

我说强烈建议直接询问次数变成 $10000$ 都可以。

## Code

```cpp
// #define cin FastIO::cin
// #define cout FastIO::cout
// #define endl '\n'
//#define int long long
using namespace std;
int n;
int s[505];
int f[505];
int pre[505];
int checkin(int u,vector<int> &v){
    if(v.empty()){
        return 0;
    }
    string s(n,'0');
    for(int x : v){
        s[x-1]='1';
    }
    cout<<"in "<<u<<" "<<s<<endl;
    int r;
    cin>>r;
    return r;
}
int checkout(int u,vector<int> &v){
    if(v.empty()){
        return 0;
    }
    string s(n,'0');
    for(int x : v){
        s[x-1]='1';
    }
    cout<<"out "<<u<<" "<<s<<endl;
    int r;
    cin>>r;
    return r;
}
int findf(int b,vector<int> &v){
    if(v.size()==1){
        return v[0];
    }
    int mid=v.size()>>1;
    vector<int> vl(v.begin(),v.begin()+mid);
    vector<int> vr(v.begin()+mid,v.end());
    if(checkin(b,vl)){
        return findf(b,vl);
    }else{
        return findf(b,vr);
    }
}
vector<int> fd;
void geta(int b,vector<int> &v){
    if(v.size()==1){
        fd.push_back(v[0]);
        return;
    }
    int mid=v.size()>>1;
    vector<int> vl(v.begin(),v.begin()+mid);
    vector<int> vr(v.begin()+mid,v.end());
    if(checkout(b,vl)){
        geta(b,vl);
        if(checkout(b,vr)){
            geta(b,vr);
        }
    }else{
        geta(b,vr);
    }
}
void solve(int l,int r){
    if(l==r){
        return;
    }
    int mid=l+r>>1;
    solve(l,mid);
    vector<int> v;
    for(int i=l;i<=mid;i++){
        if(!s[i]){
            v.push_back(i);
        }
    }
    if(!v.empty()){
        sort(v.begin(),v.end(),[](int x,int y){return f[x]>f[y];});
        for(int i=mid+1;i<=r;i++){
            if(s[i]){
                vector<int> c;
                for(int x : v){
                    if(f[x]+1>f[i]){
                        c.push_back(x);
                    }else{
                        break;
                    }
                }
                if(c.empty()){
                    continue;
                }
                if(checkin(i,c)){
                    int x=findf(i,c);
                    f[i]=f[x]+1;
                    pre[i]=x;
                }
            }
        }
    }
    vector<int> vect;
    for(int i=l;i<=mid;i++){
        if(s[i]){
            vect.push_back(i);
        }
    }
    vector<int> vec;
    for(int i=mid+1;i<=r;i++){
        if(!s[i]){
            vec.push_back(i);
        }
    }
    if(!vect.empty() && !vec.empty()){
        sort(vect.begin(),vect.end(),[](int x,int y){return f[x]>f[y];});
        vector<int> in(n+1,0);
        for(int x : vec){
            in[x]=1;
        }
        for(int b : vect){
            vector<int> vv;
            for(int x : vec){
                if(in[x] && f[b]+1>f[x]){
                    vv.push_back(x);
                }
            }
            if(vv.empty()){
                continue;
            }
            if(checkout(b,vv)){
                fd.clear();
                geta(b,vv);
                for(int x : fd){
                    f[x]=f[b]+1;
                    pre[x]=b;
                    in[x]=0;
                }
            }
        }
    }
    solve(mid+1,r);
}
int main(){
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>s[i];
        f[i]=1;
        pre[i]=0;
    }
    solve(1,n);
    int maxu=1;
    for(int i=1;i<=n;i++){
        if(f[i]>f[maxu]){
            maxu=i;
        }
    }
    vector<int> p;
    int u=maxu;
    while(u){
        p.push_back(u);
        u=pre[u];
    }
    reverse(p.begin(),p.end());
    cout<<"! "<<p.size();
    for(int x : p){
        cout<<" "<<x;
    }
    cout<<endl;
    return 0;
}
```
