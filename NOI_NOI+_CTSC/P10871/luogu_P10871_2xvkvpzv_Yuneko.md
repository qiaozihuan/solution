考虑递归构造 qwq。

若 $n \ge 4$ 且为偶数，我们可以有以下构造来削去 $2$ 行 $2$ 列：

```
xx xx xx xx xx xx 28 26
xx xx xx xx xx xx 24 25
xx xx xx xx xx xx 23 22
xx xx xx xx xx xx 20 21
xx xx xx xx xx xx 19 18
xx xx xx xx xx xx 16 17
15 12 11 08 07 02 27 04
14 13 10 09 06 03 05 01
```

奇数同理，最后三个数调整一下顺序即可。

然后会有边界情况，考虑 $n\le 4$ 怎么做。

显然 $n=1,2$ 是好做的，在此不再赘述。

$n=3,4$ 推荐的构造方式是手玩，以下给出 $n=3,4$ 的最优构造方案：

```
04 07 08
09 03 01
02 06 05
```

```
01 09 08 13
11 03 02 14
04 12 05 xx
xx 10 06 07
```

:::info[参考代码]
```cpp
ll n;
vector<pii>ans;
void f(ll x,ll y){ans.pb({x,y});}
void solve()
{
    cin>>n;
    while(1){
        // cerr<<n<<endl;
        if(n==1){
            f(1,1);
            break;
        }
        if(n==2){
            f(1,1);
            break;
        }
        if(n==3){
            f(2,3),f(3,1),f(2,2),f(1,1),f(3,3),f(3,2),f(1,2),f(1,3),f(2,1);
            break;
        }
        if(n==4){
            f(1,1),f(2,3),f(2,2),f(3,1),f(3,3),f(4,3),f(4,4),f(1,3),f(1,2),f(4,2),f(2,1),f(3,2),f(1,4),f(2,4);
            break;
        }
        f(n,n),f(n-1,n-2),f(n,n-2),f(n-1,n),f(n,n-1);
        ll pd=0;
        forr(i,n-3,1){
            if(!pd) f(n,i),f(n-1,i);
            else f(n-1,i),f(n,i);
            pd^=1; 
        }
        pd=0;
        forr(i,n-2,2){
            if(!pd) f(i,n-1),f(i,n);
            else f(i,n),f(i,n-1);
            pd^=1;
        }
        if(n&1) f(n-1,n-1),f(1,n-1),f(1,n);
        else f(1,n),f(n-1,n-1),f(1,n-1);
        n-=2;
    }
    cout<<ans.size()<<endl;
    for(auto i:ans) cout<<i.x<<' '<<i.y<<endl;
}
```
:::
