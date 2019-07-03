```java

CartInfoDTO dto = new CartInfoDTO();

public ○○○ ○○○(String userId){
	// 何と何の値を紐づけてデータを呼び起こすか
	String sql="SELECT ここ長いよ WHERE userId = ?";

	try{
		PreparedStatement ps = con.prepareStatement(sql);
		ps.setString(1, userId);
		ResultSet rs = ps.executeQuery();
		while(rs.next()){
		}
		}catch(SQLException e){
			e.printStackTrace();
		}finally{
			con.close();
		}
		return ○○○;
}
```