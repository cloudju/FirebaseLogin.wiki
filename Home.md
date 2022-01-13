Welcome to the FirebaseLogin wiki!


curl 'https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key=AIzaSyAdrU2NigoYb5kJx_U_x3YehlWO7yxeKhI' \                                                                                       
-H 'Content-Type: application/json' \                                                            
--data-binary '{"email":"cloudju.test@gmail.com","password":"Qwer!234","returnSecureToken":true}'
{
  "kind": "identitytoolkit#VerifyPasswordResponse",
  "localId": "Oy0ZTIGVFyNRfKcSPtogEBMSA3m1",
  "email": "cloudju.test@gmail.com",
  "displayName": "",
  "idToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjM1MDZmMzc1MjI0N2ZjZjk0Y2JlNWQyZDZiNTlmYThhMmJhYjFlYzIiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiJodHRwczovL3NlY3VyZXRva2VuLmdvb2dsZS5jb20vZmx1dHRlcnNhbXBsZXMtZGNhMjkiLCJhdWQiOiJmbHV0dGVyc2FtcGxlcy1kY2EyOSIsImF1dGhfdGltZSI6MTY0MjA2Mjg1MSwidXNlcl9pZCI6Ik95MFpUSUdWRnlOUmZLY1NQdG9nRUJNU0EzbTEiLCJzdWIiOiJPeTBaVElHVkZ5TlJmS2NTUHRvZ0VCTVNBM20xIiwiaWF0IjoxNjQyMDYyODUxLCJleHAiOjE2NDIwNjY0NTEsImVtYWlsIjoiY2xvdWRqdS50ZXN0QGdtYWlsLmNvbSIsImVtYWlsX3ZlcmlmaWVkIjpmYWxzZSwiZmlyZWJhc2UiOnsiaWRlbnRpdGllcyI6eyJlbWFpbCI6WyJjbG91ZGp1LnRlc3RAZ21haWwuY29tIl19LCJzaWduX2luX3Byb3ZpZGVyIjoicGFzc3dvcmQifX0.eFhj7lFdBHSsEUrxQ8b2qdNLCOJdU-_nneOOmhf9Pq0m3J589rwbnYWvlgE8LM6_94z1RSvpq8Tqu8wKKVPk4quG19JREMGS7-yrN46lXdBwivwQzXBeYV8rC2pelmNsbG5DCXjwrmQ4_5cur_QqHGkHkfAa0xc-p57NhJMAbs5H600pD95Wb-anMVawhn7ZOWncF1o9dwTIz-4g2oygW5KLkfpIEnf1px5OhXgZPnJNWmfgjb3gXCO14JsSXTgH6HHZwdMPK5kIBmgEtd0Tl_R_g2auaCeM02Eiv0LKTZ6tPM13ZSLjTIsCTRyJncCNEstP8BoCooUUraVQqhHDDQ",
  "registered": true,
  "refreshToken": "AFxQ4_rr9lARyGfI4BUbpVHZTqV_bVCO6HDhi6CUi3IaW24mNRBQgta8cR-0YQGe_xPL8T8m_bNe8-em3C7rdReA3SqkMFZjcRLZ56rejniHsRS2hWVIvsGFQ7BtTtdZ0iurzHYSrzJFxi4QDyWDsNJvBzPNtd-EoLgAzWMgrUPiBZMBHWnlWypmxtckreCGmOih6jMChuobVFcsfrvHiBKKFRYUbxaFV7d_YVohBCgWmPquW9Pb1bo",
  "expiresIn": "3600"
}