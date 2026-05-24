import { useState, useEffect } from "react";
import emailjs from "@emailjs/browser";

export default function App() {

  // ADMIN
  const adminEmail = "171717Naf@gmail.com";
  const adminPassword = "104012";

  // USERS
  const [users, setUsers] = useState(() => {
    return JSON.parse(localStorage.getItem("users")) || {};
  });

  // CURRENT USER
  const [currentUser, setCurrentUser] = useState(() => {
    return localStorage.getItem("currentUser") || null;
  });

  // ADMIN STATE
  const [isAdmin, setIsAdmin] = useState(
    localStorage.getItem("isAdmin") === "true"
  );

  // APPOINTMENTS
  const [appointments, setAppointments] = useState(() => {
    return JSON.parse(localStorage.getItem("appointments")) || {};
  });

  // SEARCH
  const [search, setSearch] = useState("");

  // DARK MODE
  const [darkMode, setDarkMode] = useState(false);

  // SAVE LOCALSTORAGE
  useEffect(() => {

    localStorage.setItem(
      "appointments",
      JSON.stringify(appointments)
    );

    localStorage.setItem(
      "users",
      JSON.stringify(users)
    );

  }, [appointments, users]);

  // REGISTER
  const register = () => {

    const email =
      document.getElementById("email").value;

    const password =
      document.getElementById("password").value;

    if (!email || !password) {
      alert("Boş bırakma!");
      return;
    }

    if (email === adminEmail) {
      alert("Bu email kullanılamaz!");
      return;
    }

    if (users[email]) {
      alert("Bu kullanıcı zaten var!");
      return;
    }

    const updatedUsers = {
      ...users,
      [email]: password
    };

    setUsers(updatedUsers);

    alert("Üyelik başarılı!");
  };

  // LOGIN
  const login = () => {

    const email =
      document.getElementById("email").value;

    const password =
      document.getElementById("password").value;

    // ADMIN LOGIN
    if (
      email === adminEmail &&
      password === adminPassword
    ) {

      setCurrentUser(email);

      localStorage.setItem(
        "currentUser",
        email
      );

      setIsAdmin(true);

      localStorage.setItem(
        "isAdmin",
        "true"
      );

      return;
    }

    // NORMAL USER
    if (users[email] !== password) {
      alert("Hatalı giriş!");
      return;
    }

    setCurrentUser(email);

    localStorage.setItem(
      "currentUser",
      email
    );

    setIsAdmin(false);

    localStorage.setItem(
      "isAdmin",
      "false"
    );

    if (!appointments[email]) {

      setAppointments({
        ...appointments,
        [email]: []
      });

    }
  };

  // LOGOUT
  const logout = () => {

    localStorage.removeItem("currentUser");
    localStorage.removeItem("isAdmin");

    setCurrentUser(null);
    setIsAdmin(false);
  };

  // ADD APPOINTMENT
  const addAppointment = () => {

    const name =
      document.getElementById("name").value;

    const phone =
      document.getElementById("phone").value;

    const date =
      document.getElementById("date").value;

    if (!name || !phone || !date) {
      alert("Tüm alanları doldur!");
      return;
    }

    const newAppointment = {
      name,
      phone,
      date
    };

    const updatedAppointments = {
      ...appointments,
      [currentUser]: [
        ...(appointments[currentUser] || []),
        newAppointment
      ]
    };

    setAppointments(updatedAppointments);

    // EMAIL GÖNDER
    emailjs.send(
      "service_b5lew3t",
      "template_5ybmm82",
      {
        name: name,
        phone: phone,
        date: date
      },
      "oDj_oezUTg-KJYDrc"
    )
    .then(() => {
      console.log("Mail gönderildi");
    })
    .catch((error) => {
      console.log(error);
    });

    // TEMİZLE
    document.getElementById("name").value = "";
    document.getElementById("phone").value = "";
    document.getElementById("date").value = "";

    alert("Randevu oluşturuldu!");
  };

  // DELETE APPOINTMENT
  const deleteAppointment = (index) => {

    const updatedUserAppointments =
      appointments[currentUser].filter(
        (_, i) => i !== index
      );

    const updatedAppointments = {
      ...appointments,
      [currentUser]: updatedUserAppointments
    };

    setAppointments(updatedAppointments);
  };

  // ADMIN PANEL
  if (isAdmin) {

    return (

      <div style={{
        minHeight: "100vh",
        background:
          darkMode
            ? "linear-gradient(135deg,#111827,#1f2937)"
            : "linear-gradient(135deg,#dbeafe,#f0fdf4)",
        padding: "30px",
        fontFamily: "Arial"
      }}>

        <div style={{
          maxWidth: "900px",
          margin: "0 auto"
        }}>

          <div style={{
            display: "flex",
            justifyContent: "space-between",
            alignItems: "center",
            marginBottom: "20px",
            gap: "10px",
            flexWrap: "wrap"
          }}>

            <h1 style={{
              fontSize: "32px",
              fontWeight: "bold",
              color: darkMode ? "white" : "black"
            }}>
              👑 Admin Panel
            </h1>

            <div style={{
              display: "flex",
              gap: "10px"
            }}>

              <button
                onClick={() => setDarkMode(!darkMode)}
                style={{
                  background: darkMode
                    ? "#facc15"
                    : "#111827",
                  color: darkMode
                    ? "black"
                    : "white",
                  border: "none",
                  padding: "10px 15px",
                  borderRadius: "12px",
                  cursor: "pointer",
                  fontWeight: "bold"
                }}
              >
                {darkMode
                  ? "☀ Açık"
                  : "🌙 Karanlık"}
              </button>

              <button
                onClick={logout}
                style={{
                  background: "red",
                  color: "white",
                  border: "none",
                  padding: "10px 15px",
                  borderRadius: "12px",
                  cursor: "pointer",
                  fontWeight: "bold"
                }}
              >
                Çıkış
              </button>

            </div>

          </div>

          {Object.keys(appointments).map((userEmail) => (

            <div
              key={userEmail}
              style={{
                background: darkMode
                  ? "rgba(31,41,55,0.85)"
                  : "rgba(255,255,255,0.8)",
                backdropFilter: "blur(14px)",
                border: "1px solid rgba(255,255,255,0.2)",
                color: darkMode
                  ? "white"
                  : "black",
                padding: "20px",
                borderRadius: "20px",
                marginBottom: "20px",
                boxShadow:
                  "0 4px 12px rgba(0,0,0,0.08)"
              }}
            >

              <h2>{userEmail}</h2>

              {(appointments[userEmail] || []).map((a, i) => (

                <div
                  key={i}
                  style={{
                    marginTop: "10px",
                    padding: "15px",
                    borderRadius: "14px",
                    background: darkMode
                      ? "#374151"
                      : "#f3f4f6"
                  }}
                >

                  👤 {a.name}

                  <br />

                  📞 {a.phone}

                  <br />

                  📅 {a.date}

                </div>

              ))}

            </div>

          ))}

        </div>

      </div>

    );
  }

  // LOGIN PAGE
  if (!currentUser) {

    return (
      <div style={{
        minHeight: "100vh",
        background:
          darkMode
            ? "linear-gradient(135deg,#111827,#1f2937)"
            : "linear-gradient(135deg,#dbeafe,#f0fdf4)",
        display: "flex",
        justifyContent: "center",
        alignItems: "center",
        fontFamily: "Arial"
      }}>

        <div style={{
          background: darkMode
            ? "rgba(31,41,55,0.85)"
            : "rgba(255,255,255,0.75)",
          backdropFilter: "blur(14px)",
          border: "1px solid rgba(255,255,255,0.2)",
          color: darkMode ? "white" : "black",
          padding: "30px",
          borderRadius: "20px",
          width: "500px",
          boxShadow:
            "0 0 20px rgba(0,0,0,0.1)"
        }}>

          <h1 style={{
            fontSize: "32px",
            margin: 0,
            fontWeight: "bold",
            letterSpacing: "-1px",
            marginBottom: "20px",
            textAlign: "center"
          }}>
            🧠 Psikolog Randevu
          </h1>

          <button
            onClick={() => setDarkMode(!darkMode)}
            style={{
              width: "100%",
              padding: "14px",
              marginBottom: "14px",
              background: darkMode
                ? "#facc15"
                : "#111827",
              color: darkMode
                ? "black"
                : "white",
              border: "none",
              borderRadius: "14px",
              cursor: "pointer",
              fontWeight: "bold"
            }}
          >
            {darkMode
              ? "☀ Açık Tema"
              : "🌙 Karanlık Tema"}
          </button>

          <input
            id="email"
            placeholder="Email"
            style={{
              width: "100%",
              padding: "14px",
              marginBottom: "14px",
              borderRadius: "12px",
              border: "1px solid #d1d5db",
              fontSize: "15px",
              outline: "none"
            }}
          />

          <input
            id="password"
            type="password"
            placeholder="Şifre"
            style={{
              width: "100%",
              padding: "14px",
              marginBottom: "14px",
              borderRadius: "12px",
              border: "1px solid #d1d5db",
              fontSize: "15px",
              outline: "none"
            }}
          />

          <button
            onClick={login}
            style={{
              width: "100%",
              padding: "14px",
              background: "#2563eb",
              color: "white",
              border: "none",
              borderRadius: "14px",
              cursor: "pointer",
              marginBottom: "14px",
              fontWeight: "bold"
            }}
          >
            Giriş Yap
          </button>

          <button
            onClick={register}
            style={{
              width: "100%",
              padding: "14px",
              background: "#16a34a",
              color: "white",
              border: "none",
              borderRadius: "14px",
              cursor: "pointer",
              fontWeight: "bold"
            }}
          >
            Üye Ol
          </button>

        </div>

      </div>
    );
  }

  // USER PANEL
  return (
    <div style={{
      minHeight: "100vh",
      background:
        darkMode
          ? "linear-gradient(135deg,#111827,#1f2937)"
          : "linear-gradient(135deg,#dbeafe,#f0fdf4)",
      display: "flex",
      justifyContent: "center",
      alignItems: "center",
      fontFamily: "Arial",
      padding: "20px"
    }}>

      <div style={{
        background: darkMode
          ? "rgba(31,41,55,0.85)"
          : "rgba(255,255,255,0.75)",
        backdropFilter: "blur(14px)",
        border: "1px solid rgba(255,255,255,0.2)",
        color: darkMode ? "white" : "black",
        padding: "30px",
        borderRadius: "20px",
        width: "500px",
        boxShadow:
          "0 0 20px rgba(0,0,0,0.1)"
      }}>

        <div style={{
          display: "flex",
          justifyContent: "space-between",
          alignItems: "center",
          gap: "10px",
          flexWrap: "wrap"
        }}>

          <h1 style={{
            fontSize: "32px",
            margin: 0,
            fontWeight: "bold"
          }}>
            🧠 Psikolog Randevu
          </h1>

          <button
            onClick={logout}
            style={{
              background: "red",
              color: "white",
              border: "none",
              padding: "10px 15px",
              borderRadius: "12px",
              cursor: "pointer",
              fontWeight: "bold"
            }}
          >
            Çıkış
          </button>

        </div>

        <h3 style={{
          marginTop: "15px"
        }}>
          Hoş geldin 👋
        </h3>

        <p style={{ fontSize: "13px" }}>
          Kullanıcı: {currentUser}
        </p>

        <p>
          Toplam Randevu:
          {" "}
          {(appointments[currentUser] || []).length}
        </p>

        <button
          onClick={() => setDarkMode(!darkMode)}
          style={{
            width: "100%",
            padding: "14px",
            marginTop: "10px",
            marginBottom: "14px",
            background: darkMode
              ? "#facc15"
              : "#111827",
            color: darkMode
              ? "black"
              : "white",
            border: "none",
            borderRadius: "14px",
            cursor: "pointer",
            fontWeight: "bold"
          }}
        >
          {darkMode
            ? "☀ Açık Tema"
            : "🌙 Karanlık Tema"}
        </button>

        <input
          placeholder="Randevu ara..."
          value={search}
          onChange={(e) => setSearch(e.target.value)}
          style={{
            width: "100%",
            padding: "14px",
            marginBottom: "14px",
            borderRadius: "12px",
            border: "1px solid #d1d5db",
            fontSize: "15px",
            outline: "none"
          }}
        />

        <input
          id="name"
          placeholder="Ad Soyad"
          style={{
            width: "100%",
            padding: "14px",
            marginBottom: "14px",
            borderRadius: "12px",
            border: "1px solid #d1d5db",
            fontSize: "15px",
            outline: "none"
          }}
        />

        <input
          id="phone"
          placeholder="Telefon"
          style={{
            width: "100%",
            padding: "14px",
            marginBottom: "14px",
            borderRadius: "12px",
            border: "1px solid #d1d5db",
            fontSize: "15px",
            outline: "none"
          }}
        />

        <input
          id="date"
          type="datetime-local"
          style={{
            width: "100%",
            padding: "14px",
            marginBottom: "14px",
            borderRadius: "12px",
            border: "1px solid #d1d5db",
            fontSize: "15px",
            outline: "none"
          }}
        />

        <button
          onClick={addAppointment}
          style={{
            width: "100%",
            padding: "14px",
            background: "#16a34a",
            color: "white",
            border: "none",
            borderRadius: "14px",
            cursor: "pointer",
            fontWeight: "bold"
          }}
        >
          Randevu Oluştur
        </button>

        <div style={{ marginTop: "20px" }}>

          <h2>Randevular</h2>

          {(appointments[currentUser] || [])
            .filter((a) =>
              a.name.toLowerCase().includes(
                search.toLowerCase()
              )
            )
            .sort((a, b) =>
              new Date(a.date) - new Date(b.date)
            )
            .map((a, i) => (

              <div
                key={i}
                style={{
                  background: darkMode
                    ? "#374151"
                    : "#f3f4f6",
                  padding: "16px",
                  borderRadius: "14px",
                  marginTop: "10px",
                  boxShadow:
                    "0 4px 12px rgba(0,0,0,0.08)"
                }}
              >

                <b>{a.name}</b>

                <br />

                📞 {a.phone}

                <br />

                📅 {a.date}

                <br /><br />

                <button
                  onClick={() => deleteAppointment(i)}
                  style={{
                    background: "red",
                    color: "white",
                    border: "none",
                    padding: "8px 12px",
                    borderRadius: "10px",
                    cursor: "pointer",
                    fontWeight: "bold"
                  }}
                >
                  Sil
                </button>

              </div>

            ))}

        </div>

      </div>

    </div>
  );
}