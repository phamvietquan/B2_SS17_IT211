Điểm không nhất quán: validateToken yêu cầu UserDetails để thực hiện userDetails.getUsername(), nhưng JwtAuthenticationFilter lại truyền null. Khi đó, lệnh username.equals(userDetails.getUsername()) sẽ ném NullPointerException (vì gọi .getUsername() trên null).

Exception này bị bắt bởi khối catch → code thiết lập SecurityContextHolder không bao giờ được thực thi → Spring Security coi request là chưa xác thực → trả về 403 Forbidden.

Ngoài ra, code gốc còn thiếu hoàn toàn việc tạo UsernamePasswordAuthenticationToken và gọi SecurityContextHolder.getContext().setAuthentication(...), nên ngay cả khi validateToken thành công, người dùng vẫn không được xác thực.