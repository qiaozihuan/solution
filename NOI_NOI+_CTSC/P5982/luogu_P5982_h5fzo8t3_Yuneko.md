参考了 @[冷却心](https://www.luogu.com.cn/user/431658) 的题解，磕头了。

# 题目链接

[P5982 [PA 2019] Trzy kule](https://www.luogu.com.cn/problem/P5982)

# 解题思路 & 参考代码

正难则反，考虑用总方案数 $2^n$ 减去三个不等式都不成立的情况即为答案。

注意到距离就是两个 01 串异或起来的 popcount 值，因此对于三个字符串的同一个位置上的字符本质不同的只有四种情况：

- $s_1 = s_2 = s_3$。
- $s_1 \neq s_2$，$s_2 = s_3$。
- $s_2 \neq s_1$，$s_1 = s_3$。
- $s_3 \neq s_1$，$s_1 = s_2$。

设这四种情况的个数分别有 $c_0,c_1,c_2,c_3$，那么枚举这三种情况有几个取的和众数不同，容易通过组合数计算方案数，时间复杂度 $O(n^4)$。

:::info[$O(n^4)$ 参考代码]
```cpp
ll n;
ll r1,r2,r3;
string s1,s2,s3;
ll c0,c1,c2,c3;
ll ans;
void solve()
{
    cin>>n>>r1>>s1>>r2>>s2>>r3>>s3;
    s1=' '+s1,s2=' '+s2,s3=' '+s3;
    forl(i,1,n)
        c0+=s1[i]==s2[i] && s1[i]==s3[i],
        c1+=s1[i]!=s2[i] && s1[i]!=s3[i],
        c2+=s2[i]!=s1[i] && s2[i]!=s3[i],
        c3+=s3[i]!=s1[i] && s3[i]!=s2[i];
    forl(i,0,c0)
        forl(j,0,c1)
            forl(k,0,c2)
                forl(l,0,c3)
                    if(i+j+(c2-k)+(c3-l)>r1 && i+(c1-j)+k+(c3-l)>r2 && i+(c1-j)+(c2-k)+l>r3)
                        ans+=C(c0,i)*C(c1,j)%mod*C(c2,k)%mod*C(c3,l)%mod;
    ans=pw(2,n,mod)-ans;
    add(ans,0);
    cout<<ans<<endl;
}
```
:::

考虑将暴力代码的三个不等式分别进行移项，发现可以得到以下式子：

- $0 \le k+l < i+j+c_2+c_3-r_1$
- $r_2-i-c_1+j-c_3 < k-l < i+c_1+c_2-j-r_3$。

那么发现对于 $k+l$，$k-l$ 两维是一个矩形查询和，所以可以直接使用二维前缀和维护这个东西，时间复杂度 $O(n^2)$。

:::info[$O(n^2)$ 参考代码]
```cpp
ll n;
ll r1,r2,r3;
string s1,s2,s3;
ll c0,c1,c2,c3;
ll ans;
/*
-k-l>r1-i-j-c2-c3 => 0<=k+l<i+j+c2+c3-r1
k-l>r2-i-c1+j-c3
-k+l>r3-i-(c1-j)-c2 => k-l<i+c1+c2-j-r3
*/
ll sum[10010][10010];
ll query(ll x,ll xx,ll y,ll yy)
{
    Max(x,0),Max(y,0),Min(xx,c2+c3),Min(yy,c2+c3);
    if(x>xx || y>yy)
        return 0;
    return (sum[xx+1][yy+1]-sum[x][yy+1]-sum[xx+1][y]+sum[x][y]+mod*6)%mod;
}
void solve()
{
    cin>>n>>r1>>s1>>r2>>s2>>r3>>s3;
    s1=' '+s1,s2=' '+s2,s3=' '+s3;
    forl(i,1,n)
        c0+=s1[i]==s2[i] && s1[i]==s3[i],
        c1+=s1[i]!=s2[i] && s1[i]!=s3[i],
        c2+=s2[i]!=s1[i] && s2[i]!=s3[i],
        c3+=s3[i]!=s1[i] && s3[i]!=s2[i];
    forl(k,0,c2)
        forl(l,0,c3)
            sum[k+l+1][k-l+c3+1]=C(c2,k)*C(c3,l)%mod;
    forl(i,0,c2+c3+1)
        forl(j,1,c2+c3+1)
            add(sum[i][j],sum[i][j-1]);
    forl(i,1,c2+c3+1)
        forl(j,0,c2+c3+1)
            add(sum[i][j],sum[i-1][j]);
    forl(i,0,c0)
        forl(j,0,c1)
            add(ans,query(0,i+j+c2+c3-r1-1,r2-i-c1+j+1,i+c1+c2-j-r3+c3-1)*C(c0,i)%mod*C(c1,j)%mod);
    ans=pw(2,n,mod)-ans;
    add(ans,0);
    cout<<ans<<endl;
}
```
:::
