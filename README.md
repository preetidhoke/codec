import { useState } from "react";

function Attendance() {
  const [attendance, setAttendance] = useState("present");

  const changeAttendance = () => {
    if (attendance === "present") {
      setAttendance("absent");
    } else {
      setAttendance("present");
    }
  };

  return (
    <div>
      <p>Change Attendance:{attendance}</p>
      
      <button onClick={changeAttendance}>
        Change Attendance
      </button>
    </div>
  );
}

export default Attendance;
