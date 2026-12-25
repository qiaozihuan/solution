## 分析
先转化一下题意，对于一组询问 $L≤i≤R$，若位置 $i$ 可以成为目标，前提是 $i$ 前面的比它小的元素都选了，且算上它自己不超过 $k$ 个。

反过来想，假定 $i$ 位置是第 $k$ 个目标位置。那么第 $1$ 个目标位置最远在哪呢？其实是从右往左数 $[1, i-1]$ 中第 $k$ 个小于 $A_i$ 的值的位置 $+1$。记每个点最远从 $M_i$ 开始选。所以如果存在 $L≤j<M_i$ 且 $A_j<A_i$ 那么 $i$ 这个位置肯定不能被选。于是转化成了一个二维数点问题。至于为什么要 $+1$，边界问题可以自己思考一下。

得到 $M_i$ 后，问题就转化为这样：给定范围 $[L,R]$ 求 $M_i≤L$ 的数量。离线二维数点模板。

## 实现
求 $M_i$ 可以使用树状数组根据 $A_i$ 的值从小到大依次插入其位置 $i$，二分求得即可。
```cpp
int R=pos[i];
int l=1,r=R;
while(l<=r){
    int mid=l+r>>1;
    if(ask(R,tr)-ask(mid-1,tr)<k){
        r=mid-1;
    } else {
        l=mid+1;
    }
}
M[pos[i]]=l;
```
但是这样是双 $\log$ 的，利用树状数组的性质可以优化到单 $\log$。
```cpp
int find(int R,int *tr){//s[mid~r]=s[1~r]-s[1,mid-1]=k-1; 
    int res=ask(R,tr)-k+1;
    if(res<=0) return 1;
    int pos=0,sum=0,bit=1;
    while(bit<=R) bit<<=1;//初始步长
    bit>>=1;
    for(int s=bit;s>0;s>>=1){//从高位到低位逐步确定位置
        int nxt=pos+s;
        if(nxt>R) continue;
        if(sum+tr[nxt]<res){
            sum+=tr[nxt];
            pos=nxt;
        }
    }
    return pos+2;//第k个1在pos+1位置
}
```

接下来就是离线二维数点模板。本质上是差分求面积。不会可以看 [P10814](https://www.luogu.com.cn/problem/P10814)。就是一模一样的问题。

## 主函数代码
```cpp
for(int i=1;i<=n;i++){
    cin>>a[i];
    pos[a[i]]=i;
    M[i]=0;
}
for(int i=1;i<=n;i++){
    int R=pos[i];
    M[pos[i]]=find(R,tr);
    add(pos[i],1,tr);
}
for(int i=1;i<=m;i++){//全是板子
    int l,r; cin>>l>>r;
    int x=l;//M<=l的个数
    vec[l-1].push_back({x,i,-1});
    vec[r].push_back({x,i,1});
}
for(int i=1;i<=n;i++){
    add(M[i],1,tr2);
    for(int j=0;j<vec[i].size();j++){
        ans[vec[i][j].id]+=vec[i][j].v*ask(vec[i][j].x,tr2);
    }
}
for(int i=1;i<=m;i++){
    cout<<ans[i]<<"\n";
}
```
## 其他
如果你觉得你写的很正确却 $0$ 分，思考你的边界是不是算成了第 $k-1$ 个小于 $A_i$ 的值的位置。你可能认为包含 $A_i$ 正好是 $k$ 个呀。那左端点就不能从比它大的值开始吗？所以正确左端点见上文。
