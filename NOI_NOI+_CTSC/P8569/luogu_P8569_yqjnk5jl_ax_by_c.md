拆位统计全 $0$ 段，得到 $O(n\log V)$ 做法。

```cpp
int n;ull res,len[LV];
void main(){
    READ::init(n);rep(i,1,n){
        ull a=READ::read();
        rep(j,0,LV-1){
            len[j]++;
            if(a>>j&1)len[j]=0;
            res+=len[j]<<j;
        }
    }
    cout<<(-(n*1ull*(n+1)/2)-res)<<'\n';
}
```

考虑转置，对每个位 $i$ 用 `ull` 记录哪些 $len_j$ 第 $i$ 位是 $1$，模拟二进制加法即可。由于只有 $\log n$ 个位，时间复杂度 $O(n\log n)$。

```cpp
int n;ull a,t1,t2,res,val[LN];
void main(){
    READ::init(n);rep(i,1,n){
        a=READ::read(),t1=-1;rep(j,0,LN-1){
            t2=t1&val[j],val[j]^=t1,t1=t2;
            val[j]^=val[j]&a,res+=val[j]<<j;
        }
    }
    cout<<(-(n*1ull*(n+1)/2)-res)<<'\n';
}
```

常数较小，可以通过。运行时间 1.2s。

考虑进一步优化，观察上述做法，注意到前缀会把 $\log n$ 卡满，于是考虑分治。

那么对于长度为 $len$ 的分治区间，只有 $\log len$ 位，合并时模拟二进制乘法，时间复杂度 $T(n)=2T(\frac{n}{2})+O(\log^2n)=O(n)$。

但是空间被卡了。考虑二进制分组，扫前缀时维护大小为 $2^{k_1}>\dots>2^{k_m}$ 的若干块，每当 $2^{k_i}=2^{k_{i+1}}$ 进行合并，这样空间复杂度 $O(\log^2n)$。

没有代码，要被声讨了。
