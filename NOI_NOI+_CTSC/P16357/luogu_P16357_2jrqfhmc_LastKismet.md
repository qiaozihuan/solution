首先考虑 $n$ 为偶数的情况。此时要求所有颜色均有偶数个，构造是简单的。

其次考虑 $n$ 为奇数的情况。显然只能有至多一个颜色只有一个，若有直接填中间，没有就从一个奇数个数颜色拉过来填中间，然后把所有偶数段填到两侧。

考虑剩下的部分，也就是有偶数个奇数个数颜色要填。我们把多余的同色对依旧放在两侧，得到所有颜色都只有三个的局面。

然后开始人类智慧。我们将这些颜色按“两个在左边”和“两个在右边”分为两组，对于第一组，我们在左侧贴着中点进行 `abcabc` 的构造，在右侧贴着边界进行 `*c*b*a` 的构造，符合条件。然后对于第二组，在左侧贴着边界进行 `def` 的构造，在右侧依次在剩下的位置中填入 `deff*e*d*`，符合条件。

```cpp
void MAIN(){
	#define MultiTasks
    const int N=2e5+5;
    int n,k;read(n,k);
    sto int c[N],a[N];rep(i,1,k)c[i]=0;
    rep(i,1,n){sto int x;read(x);++c[x];}
    if(n&1){
        int c1(0);rep(i,1,k)if(c[i]==1)
            if(!c1)c1=i;else goto NO;
        int lm=0;
        vec<int> as;rep(i,1,k)if(i!=c1)
            if(c[i]&1)as.pub(i);
            else{rep(j,1,c[i]>>1)a[lm+1]=a[n-lm]=i,++lm;}
        if(c1)a[n+1>>1]=c1;
        else {a[n+1>>1]=c1=as.back();rep(j,1,c[as.back()]>>1)a[lm+1]=a[n-lm]=c1,++lm;as.pob();}
        // cerr<<c1<<"\n";
        for(auto i:as){rep(j,1,c[i]-3>>1)a[lm+1]=a[n-lm]=i,++lm;}
        int t=as.size(),m=n+1>>1;
        repl(i,0,t>>1)a[m-t+i]=a[m-t/2+i]=a[m+3*t/2-i*2]=as[i];
        repl(i,t>>1,t)a[m-3*t/2+i-t/2]=a[m+1+i-t/2]=a[m+3*t/2-1-(i-t/2)*2]=as[i];
        goto YES;
    }else{
        rep(i,1,k)if(c[i]&1)goto NO;
        rep(i,1,k){
            rep(j,1,c[i]>>1)a[c[i-1]/2+j]=a[n-(c[i-1]/2+j)+1]=i;
            c[i]+=c[i-1];
        }goto YES;
    }
    NO:return put("NO"),void();
    YES:put("YES");rep(i,1,n)put(a[i],i==n);
}
```
